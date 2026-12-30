# sql-practice
SQL query practice — joins, window functions, aggregations. Companion to my Power BI dashboard work.

SQL stands for Structured Query Language
SQL lets you access and manipulate databases
SQL became a standard of the American National Standards Institute (ANSI) in 1986, and of the International Organization for Standardization (ISO) in 1987

**RDBMS**
RDBMS stands for Relational Database Management System.
RDBMS is the basis for SQL, and for all modern database systems such as MS SQL Server, IBM DB2, Oracle, MySQL, and Microsoft Access.
The data in RDBMS is stored in database objects called tables. A table is a collection of related data entries and it consists of columns and rows.

**SQL keywords are NOT case sensitive: select is the same as SELECT**

A SQL query refers to a block of code that defines what data you’d like to pull from your database. For data analysts, this is generally the start of any analysis. Here is a basic SQL query breakdown:

**SELECT**: Defines columns/fields to pull | To select ALL columns, without specifying every column name, use the SELECT * syntax
  The SELECT DISTINCT statement is used to return only distinct (unique) values.// SELECT DISTINCT Country FROM Customers;
  In a table, a column may contain several duplicate values - and sometimes you want to list only the unique values.
  By using the COUNT() function with the DISTINCT keyword, we can count the number of unique countries.// SELECT COUNT(DISTINCT Country) FROM Customers;

**FROM**: Specifies table(s) to pull from

**WHERE**: Filters data on a condition (or conditions)
  The WHERE clause is used to filter records.
  The WHERE clause is used to extract only those records that fulfill a specific condition. //SELECT * FROM Customers WHERE Country = 'Mexico';
  The WHERE clause is not only used in SELECT statements, it is also used in UPDATE, DELETE, etc.
  The WHERE clause can contain one or many AND operators.
  The AND operator is used to filter records based on more than one condition.
  **Note**: The AND operator displays a record if all the conditions are TRUE.
  The **NOT** operator is used in the WHERE clause to return all records that DO NOT match the specified criteria. It reverses the result of a condition from true   to false and vice-versa.
  The following SQL selects all customers that are NOT from Spain:
  Select only the customers that are NOT from Spain // SELECT * FROM Customers WHERE NOT Country = 'Spain';
  The NOT operator is also used in combination with other operators to exclude data, such as:
 **NOT LIKE**
  **NOT BETWEEN**
  **NOT IN**
  **IS NOT NULL**
 **NOT EXISTS**

1) The NOT LIKE operator is used in the WHERE clause to exclude rows that match a specified character pattern.
There are two wildcards often used in conjunction with the NOT LIKE operator:
**A percent sign %**- represents zero, one, or multiple characters
**A underscore sign _**- represents a single character
The following SQL selects all customers that do NOT start with the letter "A" // SELECT * FROM Customers WHERE CustomerName NOT LIKE 'A%';

2) The NOT BETWEEN operator is used in the WHERE clause to select rows where a value falls outside a specified inclusive range.
The NOT BETWEEN operator can be used with numeric, text, or date values.
The following SQL selects all customers with a CustomerID NOT between 10 and 60// SELECT * FROM Customers WHERE CustomerID NOT BETWEEN 10 AND 60;

3) The NOT IN operator is used in the WHERE clause to exclude rows that match any value in a specified list or a subquery result set.
The following SQL selects all customers with City NOT IN "Paris" or "London"// SELECT * FROM Customers WHERE City NOT IN ('Paris', 'London');

4) The "NOT Greater Than" condition is expressed with the NOT operator in conjunction with the standard greater than or equal to (>=) operator.
The following SQL selects all customers with a CustomerID not greater than 50 // SELECT * FROM Customers WHERE NOT CustomerID > 50;

5) The "NOT Less Than" condition is expressed with the NOT operator in conjunction with the standard less than or equal to (<=) operator.
The following SQL selects all customers with a CustomerID not less than 50 // SELECT * FROM Customers WHERE NOT CustomerId < 50;

**GROUP BY**: Group rows based on one or more columns
  The ORDER BY keyword is used to sort the result-set in ascending or descending order.
  The ORDER BY keyword sorts the result-set in ascending order (ASC) by default.
  Sort the products from lowest to highest price // SELECT * FROM Products ORDER BY Price;

**ORDER BY**: Define sort order
  The ORDER BY keyword is used to sort the result-set in ascending or descending order.
  The ORDER BY keyword sorts the result-set in ascending order (ASC) by default.
  Sort the products from lowest to highest price// SELECT * FROM Products  ORDER BY Price;
  To sort the records in descending order, use the **DESC** keyword.
  Sort the products from highest to lowest price// SELECT * FROM Products ORDER BY Price DESC;
  Select all Spanish customers that starts with either "G" or "R" // SELECT * FROM Customers WHERE Country = 'Spain' AND (CustomerName LIKE 'G%' OR CustomerName     LIKE 'R%');
  Without parenthesis, the SQL above will return all customers from Spain that starts with a "G", plus all customers that starts with an "R", regardless of the      country value // SELECT * FROM Customers WHERE Country = 'Spain' AND CustomerName LIKE 'G%' OR CustomerName LIKE 'R%';

**The INSERT INTO** statement is used to insert new records in a table.
It is possible to write the INSERT INTO statement in two ways:

**Syntax 1:** Specify both the column names and the values to be inserted:
INSERT INTO table_name (column1, column2, column3, ...)
VALUES (value1, value2, value3, ...);

**Syntax 2:** If you insert values for ALL the columns of the table, you can omit the column names.
However, the order of the values must be in the same order as the columns in the table:
INSERT INTO table_name
VALUES (value1, value2, value3, ...);

Here we insert values for ALL the columns of the table, so we omit the column names.
CustomerID	CustomerName	ContactName	Address	City	PostalCode	Country
89	White Clover Markets	Karl Jablonski	305 - 14th Ave. S. Suite 3B	Seattle	98128	USA
90  Wilman Kala	Matti Karttunen	Keskuskatu 45	Helsinki	21240	Finland
91  Wolski	Zbyszek	ul. Filtrowa 68	Walla	01-012	Poland

The following SQL inserts a new record in the "Customers" table:
INSERT INTO Customers
VALUES ('Cardinal', 'Tom B. Erichsen', 'Skagen 21', 'Stavanger', '4006', 'Norway');

++Insert Data Only in Specific Columns++
Here we insert values only in some specific columns of the table.
The following SQL inserts a new record - but only inserts data in the "CustomerName", "City", and "Country" columns (CustomerID will be updated automatically):

Example
INSERT INTO Customers (CustomerName, City, Country)
VALUES ('Cardinal', 'Stavanger', 'Norway');

The last record in the "Customers" table will now look like this:
CustomerID	CustomerName	ContactName	Address	City	PostalCode	Country
92	Cardinal	null	null	Stavanger	null	Norway

**NULL VALUE**
If a field in a table is optional, it is possible to insert or update a record without adding any value to this field. This way, the field will be saved with a NULL value.
A NULL value represents an unknown, missing, or inapplicable data in a database field. It is not a value itself, but a placeholder to indicate the absence of data.
Note: A NULL value is different from zero (0) or an empty string (''). A field with a NULL value is one that has been left blank upon record creation.
It is not possible to test for NULL values with comparison operators, such as =, <, or <>.
We will have to use the IS NULL and IS NOT NULL operators instead.
++The IS NULL Operator++
The IS NULL operator is used to test for empty values (NULL values).
The following SQL lists all customers with a NULL value in the "Address" field:
Example
SELECT CustomerName, ContactName, Address
FROM Customers
WHERE Address IS NULL;
Tip: Always use IS NULL to look for NULL values.

++The IS NOT NULL Operator++
The IS NOT NULL operator is used to test for non-empty values (NOT NULL values).
The following SQL lists all customers with a value in the "Address" field:
Example
SELECT CustomerName, ContactName, Address
FROM Customers
WHERE Address IS NOT NULL;

**UPDATE** statement is used to update or modify one or more records in a table.
UPDATE Syntax:
UPDATE table_name
SET column1 = value1, column2 = value2, ...
WHERE condition;
Note: Be careful when updating records in a table! Notice the WHERE clause in the UPDATE statement. The WHERE clause specifies which record(s) that should be updated. If you omit the WHERE clause, all records in the table will be updated!
Before Table:
CustomerID	CustomerName	ContactName	Address	City	PostalCode	Country
1 Alfreds Futterkiste	Maria Anders	Obere Str. 57	Berlin	12209	Germany
UPDATE Table
The following SQL updates the record with CustomerID = 1, with a new contact person AND a new city.
Example
UPDATE Customers
SET ContactName = 'Alfred Schmidt', City= 'Frankfurt'
WHERE CustomerID = 1;

The selection from the "Customers" table will now look like this:
After Table:
CustomerID	CustomerName	ContactName	Address	City	PostalCode	Country
1 Alfreds Futterkiste	Alfred Schmidt	Obere Str. 57	Frankfurt	12209	Germany

++UPDATE Multiple Records++
The WHERE clause determines which records that will be updated.
The following SQL will update the ContactName to "Juan" for ALL records where country is "Mexico":

Example
UPDATE Customers
SET ContactName='Juan'
WHERE Country='Mexico';

The selection from the "Customers" table will now look like this:
CustomerID	CustomerName	ContactName	Address	City	PostalCode	Country
1 Alfreds Futterkiste	Alfred Schmidt	Obere Str. 57	Frankfurt	12209	Germany
2	Ana Trujillo Emparedados y helados	Juan	Avda. de la Constitución 2222	México D.F.	05021	Mexico
3	Antonio Moreno Taquería	Juan	Mataderos 2312	México D.F.	05023	Mexico
4 Around the Horn	Thomas Hardy	120 Hanover Sq.	London	WA1 1DP	UK
5	Berglunds snabbköp	Christina Berglund	Berguvsvägen 8	Luleå	S-958 22	Sweden

//Update Warning//
Be careful when updating records. If you omit the WHERE clause, ALL records will be updated!
The following SQL will update the ContactName to "Juan" for ALL records:
Example
UPDATE Customers
SET ContactName='Juan';

The selection from the "Customers" table will now look like this:
CustomerID	CustomerName	ContactName	Address	City	PostalCode	Country
1 Alfreds Futterkiste	**Juan**	Obere Str. 57	Frankfurt	12209	Germany
2	Ana Trujillo Emparedados y helados	**Juan**	Avda. de la Constitución 2222	México D.F.	05021	Mexico

**LIMIT**: Limit the total number of records returned

UPDATE - updates data in a database
DELETE - deletes data from a database
INSERT INTO - inserts new data into a database
CREATE DATABASE - creates a new database
ALTER DATABASE - modifies a database
CREATE TABLE - creates a new table
ALTER TABLE - modifies a table
DROP TABLE - deletes a table

**The DELETE** statement is used to delete existing records in a table.

DELETE Syntax:
DELETE FROM table_name WHERE condition;
Note: Be careful when deleting records in a table! Notice the WHERE clause in the DELETE statement. The WHERE clause specifies which record(s) should be deleted. If you omit the WHERE clause, all records in the table will be deleted!
++SQL DELETE Example++
The following SQL deletes the customer "Alfreds Futterkiste" from the "Customers" table:
Example
DELETE FROM Customers WHERE CustomerName='Alfreds Futterkiste';

Delete All Records
It is possible to delete all records in a table, without deleting the table. This means that the table structure, attributes, and indexes will be intact.
Syntax
DELETE FROM table_name;
The following SQL deletes ALL records in the "Customers" table, without deleting the table:
Example
DELETE FROM Customers;
Delete a Table
To delete the table completely, use the DROP TABLE statement:
Syntax
DROP TABLE table_name;

The following SQL drops the entire "Customers" table:
Example
Delete entire "Customers" table:
DROP TABLE Customers;

The SQL **SELECT TOP** Clause
The SELECT TOP clause is used to limit the number of records to return.
The SELECT TOP clause is useful on large tables with thousands of records. Returning a large number of records can impact performance.
The following SQL selects only the first 3 records of the "Customers" table:
Example
Select only the first 3 records of the Customers table:
SELECT TOP 3 * FROM Customers;
Note: Not all database systems support the SELECT TOP clause. MySQL supports the LIMIT clause to select a limited number of records, while Oracle uses FETCH FIRST n ROWS ONLY.

SELECT TOP with WHERE
The following SQL selects the first three records from the "Customers" table, where Country is "Germany" (for SQL Server/MS Access):
Example
SELECT TOP 3 * FROM Customers
WHERE Country = 'Germany';

SELECT TOP and ORDER BY
Add the ORDER BY keyword when you want to sort the result, and return the first 3 records of the sorted result.
For SQL Server and MS Access:
Example
Sort the result reverse alphabetically by CustomerName, and return the first 3 records:
SELECT TOP 3 * FROM Customers
ORDER BY CustomerName DESC;

**SQL Aggregate Functions**
An aggregate function is a function that performs a calculation on a set of values, and returns a single value.
Aggregate functions are often used with the GROUP BY clause of the SELECT statement. The GROUP BY clause splits the result-set into groups of values and the aggregate function can be used to return a single value for each group.

The most commonly used SQL aggregate functions are:
MIN() - returns the smallest value of a column
MAX() - returns the largest value of a column
COUNT() - returns the number of rows in a set
SUM() - returns the sum of a numerical column
AVG() - returns the average value of a numerical column
Aggregate functions ignore null values (except for COUNT(*)).

1) The SQL MIN() Function
The MIN() function returns the smallest value of the selected column.
The MIN() function works with numeric, string, and date data types.
MIN() Example
Return the lowest price in the Price column, in the "Products" table:
SELECT MIN(Price)
FROM Products;

Set Column Name (Alias)
When using MIN(), the returned column will not have a name.
Use the AS keyword to give the column a descriptive name:
Example
SELECT MIN(Price) AS SmallestPrice
FROM Products;

Use MIN() with GROUP BY
Here we use the MIN() function and the GROUP BY clause, to return the smallest price for each category in the Products table:
Example
SELECT MIN(Price) AS SmallestPrice, CategoryID
FROM Products
GROUP BY CategoryID;
Use MIN() with Date Column
The following SQL returns the earliest BirthDate in the BirthDate column, in the Employees table:
Example
SELECT MIN(BirthDate) AS EarliestBirthdate
FROM Employees;

2) The SQL MAX() Function
The MAX() function returns the largest value of the selected column.
The MAX() function works with numeric, string, and date data types.

MAX Example
Return the highest price in the Price column, in the "Products" table:
SELECT MAX(Price)
FROM Products;

Set Column Name (Alias)
When you use MAX(), the returned column will not have a name.
Use the AS keyword, to give the column a descriptive name:
Example
SELECT MAX(Price) AS HighestPrice
FROM Products;

Use MAX() with Date Column
The following SQL returns the latest BirthDate in the BirthDate column, in the Employees table:
Example
SELECT MAX(BirthDate) AS LatestBirthdate
FROM Employees;

Use MAX() with GROUP BY
Here we use the MAX() function and the GROUP BY clause, to return the highest price for each category in the Products table:
Example
SELECT MAX(Price) AS HighestPrice, CategoryID
FROM Products
GROUP BY CategoryID;

The **COUNT()** function returns the number of rows that matches a specified criterion.
COUNT() Syntax
SELECT COUNT([DISTINCT] column_name | *)
FROM table_name
WHERE condition;

The behavior of COUNT() depends on the argument used within the parentheses:
COUNT(*) - Counts the total number of rows in a table (including NULL values).
COUNT(columnname) - Counts all non-null values in the column.
COUNT(DISTINCT columnname) - Counts only the unique, non-null values in the column.
Using COUNT(*)
The following SQL uses COUNT(*), and counts the total number of rows in the "Products" table (will include NULL values):
Example
SELECT COUNT(*)
FROM Products;

Using COUNT(column_name)
The COUNT(column_name) counts all non-null values in the specified column.
The following SQL counts all non-null values of the "ProductName" column:
Example
SELECT COUNT(ProductName)
FROM Products;

Using COUNT(DISTINCT column_name)
You can ignore duplicates by using the DISTINCT keyword.
The COUNT(DISTINCT column_name) counts only the unique, non-null values in the column.
If DISTINCT is specified, rows with the same value for the specified column will be counted as one.
The following SQL counts the unique, non-null values of the "Price" column:
Example
How many different prices are there in the "Products" table:
SELECT COUNT(DISTINCT Price)
FROM Products;

Add a **WHERE** Clause
You can add a WHERE clause to specify conditions:
Example
Count the number of products where Price is higher than 20:
SELECT COUNT(ProductID)
FROM Products
WHERE Price > 20;

++Use an Alias++
When using COUNT(), the returned column will not have a name. Use the AS keyword to give the column a descriptive name.
Example
Name the "count" column "Number of records":
SELECT COUNT(*) AS [Number of records]
FROM Products;

Use COUNT() with GROUP BY
Here we use the COUNT() function and the GROUP BY clause, to return the number of records for EACH category in the "Products" table:
Example
SELECT COUNT(*) AS [Number of records], CategoryID
FROM Products
GROUP BY CategoryID;

The SQL **SUM()** Function
The SUM() function is used to calculate the total sum of values within a numeric column.
The SUM() function ignores NULL values in the column.
The following SQL returns the sum of the Quantity field in the "OrderDetails" table:
Example
SELECT SUM(Quantity)
FROM OrderDetails;

Add a WHERE Clause
You can add a WHERE clause to specify conditions.
The following SQL returns the sum of the Quantity field for the product with ProductID = 11, in the "OrderDetails" table:
Example
SELECT SUM(Quantity)
FROM OrderDetails
WHERE ProductId = 11;

Use an Alias
Give the summarized column a name by using the AS keyword.
Example
Name the column "total":
SELECT SUM(Quantity) AS total
FROM OrderDetails;

Use SUM() with GROUP BY
Here we use the SUM() function and the GROUP BY clause, to return the Quantity for EACH OrderID in the "OrderDetails" table:
Example
SELECT OrderID, SUM(Quantity) AS [Total Quantity]
FROM OrderDetails
GROUP BY OrderID;

SUM() With an Expression
The parameter inside the SUM() function can also be an expression.
If we assume that each product in the "OrderDetails" table costs 10 dollars, we can find the total earnings in dollars by multiply each quantity with 10:
Example
Use an expression inside the SUM() function:
SELECT SUM(Quantity * 10)
FROM OrderDetails;

The SQL **AVG()** Function
The AVG() function returns the average value of a numeric column.
The AVG() function ignores NULL values in the column.
Example
Find the average price of all products:
SELECT AVG(Price)
FROM Products;
++Note: NULL values are ignored++

Add a WHERE Clause
You can add a WHERE clause to specify conditions:
Example
Return the average price of products in category 1:
SELECT AVG(Price)
FROM Products
WHERE CategoryID = 1;

Use an Alias
Give the AVG column a name by using the AS keyword.
Example
Name the column "average price":
SELECT AVG(Price) AS [average price]
FROM Products;

Higher Than Average
To list all records with a higher price than average, we can use the AVG() function in a sub query:
Example
Return all products with a higher price than the average price:
SELECT * FROM Products
WHERE Price > (SELECT AVG(Price) FROM Products);

Use AVG() with GROUP BY
Here we use the AVG() function and the GROUP BY clause, to return the average price for EACH category in the "Products" table:
Example
SELECT AVG(Price) AS AveragePrice, CategoryID
FROM Products
GROUP BY CategoryID;

The **LIKE** operator is used in a WHERE clause to search for a specified pattern within a column's text data.
There are two wildcards often used in conjunction with the LIKE operator:
A percent sign % - represents zero, one, or multiple characters
A underscore sign _ - represents a single character
The following SQL selects all customers that starts with the letter "a":
Example
Select all customers that starts with the letter "a":
SELECT * FROM Customers
WHERE CustomerName LIKE 'a%';

The % Wildcard
The % wildcard represents any number of characters, even zero characters.
Example
Return all customers from a City that contains the character sequence 'on':
SELECT * FROM Customers
WHERE city LIKE '%on%';

The _ Wildcard
The _ wildcard represents one single character.
It can be any character or number, but each _ represents one, and only one, character.
Example
Return all customers from a City that starts with 'l' followed by one wildcard character, then 'nd' and then two wildcard characters:
SELECT * FROM Customers
WHERE city LIKE 'l_nd__';

Starts With
To return records that starts with a specific letter or phrase, add the % at the end of the letter or phrase.
Example
Return all customers that starts with 'La':
SELECT * FROM Customers
WHERE CustomerName LIKE 'La%';
++Tip: You can also combine any number of conditions using AND or OR operators.++
Example
Return all customers that starts with 'a' or starts with 'b':
SELECT * FROM Customers
WHERE CustomerName LIKE 'a%' OR CustomerName LIKE 'b%';

Ends With
To return records that ends with a specific letter or phrase, add the % at the beginning of the letter or phrase.
Example
Return all customers that ends with 'a':
SELECT * FROM Customers
WHERE CustomerName LIKE '%a';
Tip: You can also combine "starts with" and "ends with":
Example
Return all customers that starts with "b" and ends with "s":
SELECT * FROM Customers
WHERE CustomerName LIKE 'b%s';

Contains
To return records that contains a specific letter or phrase, add the % both before and after the letter or phrase.
Example
Return all customers that contains the phrase 'or'
SELECT * FROM Customers
WHERE CustomerName LIKE '%or%';

Combine Wildcards
Any wildcard, like **%** and **_** , can be used in combination with other wildcards.
Example
Return all customers that starts with "a" and are at least 3 characters in length:
SELECT * FROM Customers
WHERE CustomerName LIKE 'a__%';

Example
Return all customers that have "r" in the second position:
SELECT * FROM Customers
WHERE CustomerName LIKE '_r%';

Without Wildcards
If no wildcard is specified, the phrase has to have an exact match to return a result.
Example
Return all customers from Spain:
SELECT * FROM Customers
WHERE Country LIKE 'Spain';

A wildcard character is used to substitute one or more characters in a string.
Wildcard characters are used with the LIKE operator. The LIKE operator is used in a WHERE clause to search for a specified pattern in a column.
Example
Return all customers that starts with the letter 'a':
SELECT * FROM Customers
WHERE CustomerName LIKE 'a%';

Using the **%** Wildcard
The % wildcard represents any number of characters, even zero characters.
Example
Return all customers that ends with the pattern 'es':
SELECT * FROM Customers
WHERE CustomerName LIKE '%es';

Example
Return all customers that contains the pattern 'mer':
SELECT * FROM Customers
WHERE CustomerName LIKE '%mer%';

Using the **_** Wildcard
The _ wildcard represents a single character.
It can be any character or number, but each _ represents one, and only one, character.
Example
Return all customers with a City starting with any character, followed by "ondon":
SELECT * FROM Customers
WHERE City LIKE '_ondon';
Example
Return all customers with a City starting with "L", followed by any 3 characters, ending with "on":
SELECT * FROM Customers
WHERE City LIKE 'L___on';

Using the **[]** Wildcard
The [] wildcard returns a result if any of the characters inside gets a match.
Example
Return all customers starting with either "b", "s", or "p":
SELECT * FROM Customers
WHERE CustomerName LIKE '[bsp]%';

Using the **-** Wildcard
The - wildcard allows you to specify a range of characters inside the [] wildcard.
Example
Return all customers starting with "a", "b", "c", "d", "e" or "f":
SELECT * FROM Customers
WHERE CustomerName LIKE '[a-f]%';

Combine Wildcards
Any wildcard, like % and _ , can be used in combination with other wildcards.
Example
Return all customers that starts with "a" and are at least 3 characters in length:
SELECT * FROM Customers
WHERE CustomerName LIKE 'a__%';
Example
Return all customers that have "r" in the second position:
SELECT * FROM Customers
WHERE CustomerName LIKE '_r%';

Without Wildcard
If no wildcard is specified, the phrase has to have an exact match to return a result.
Example
Return all customers from Spain:
SELECT * FROM Customers
WHERE Country LIKE 'Spain';

The **IN** operator is used in the WHERE clause to check if a specified column's value matches any value within a provided list.
The IN operator functions as a shorthand for multiple OR conditions, making queries shorter and more readable.
The following SQL uses the IN operator to select all customers from Germany, France, or UK:
Example
SELECT * FROM Customers
WHERE Country IN ('Germany', 'France', 'UK');
The following SQL uses multiple OR conditions to select all customers from Germany, France, or UK (same result, but longer code):
Example
SELECT * FROM Customers
WHERE Country = 'Germany' OR Country = 'France' OR Country = 'UK';

By using the NOT IN operator, you return all records that are NOT any of the values in the list.
Example
Return all customers that are NOT from 'Germany', 'France', or 'UK':
SELECT * FROM Customers
WHERE Country NOT IN ('Germany', 'France', 'UK');

IN (SELECT)
You can also use IN with a subquery in the WHERE clause.
With a subquery you can return all records from the main query that are present in the result of the subquery.
The following SQL returns all customers who also have an order in the "Orders" table:
Example
SELECT * FROM Customers
WHERE CustomerID IN (SELECT CustomerID FROM Orders);

NOT IN (SELECT)
The result in the example above returned 74 records, that means that there are 17 customers that haven't placed any orders.
Let us check if that is correct, by using the NOT IN operator.
The following SQL returns all customers who do NOT have any orders in the "Orders" table:
Example
SELECT * FROM Customers
WHERE CustomerID NOT IN (SELECT CustomerID FROM Orders);

The **BETWEEN** operator is used in the WHERE clause to select values within a specified range.
The range is inclusive - the beginning and end values of the range are included in the results.
The values can be numbers, text, or dates.
Example
Select all products with a price between 10 and 20:
SELECT * FROM Products
WHERE Price BETWEEN 10 AND 20;

The NOT BETWEEN operator is used in the WHERE clause to select values outside a specified range.
The following SQL returns all products with a price NOT between 10 and 20:
Example
SELECT * FROM Products
WHERE Price NOT BETWEEN 10 AND 20;

BETWEEN with IN
The following SQL returns all products with a price between 10 and 20. In addition, the CategoryID must be either 1, 2 or 3:
Example
SELECT * FROM Products
WHERE Price BETWEEN 10 AND 20
AND CategoryID IN (1,2,3);

BETWEEN Text Values
The following SQL selects all products with a ProductName alphabetically between 'Geitost' and 'Louisiana Hot Spiced Okra':
Example
SELECT * FROM Products
WHERE ProductName BETWEEN 'Geitost' AND 'Louisiana Hot Spiced Okra'
ORDER BY ProductName;

NOT BETWEEN Text Values
The following SQL selects all products with a ProductName NOT between 'Geitost' and 'Louisiana Hot Spiced Okra':
Example
SELECT * FROM Products
WHERE ProductName NOT BETWEEN 'Geitost' AND 'Louisiana Hot Spiced Okra'
ORDER BY ProductName;

BETWEEN Dates
The BETWEEN operator is useful for filtering records within a specific date or time period. Ensure the date format matches the database (e.g. 'YYYY-MM-DD').
The following SQL selects all orders placed in July, 1996:
Example
SELECT * FROM Orders
WHERE OrderDate BETWEEN '1996-07-01' AND '1996-07-31';

An alias is created with the **AS** keyword, and is often used to make a column name more readable.
An alias only exists for the duration of that query.
Alias for Columns
The following SQL creates two aliases, one for the CustomerID column and one for the CustomerName column:
Example
SELECT CustomerID AS ID, CustomerName AS Customer
FROM Customers;

Aliases with Spaces
If you want your alias to contain one or more spaces, like "My Great Products", surround the aliasname with square brackets or double quotes:
Example
Using [square brackets] for aliases with space characters:
SELECT ProductName AS [My Great Products]
FROM Products;

OR:

Example
Using "double quotes" for aliases with space characters:
SELECT ProductName AS "My Great Products"
FROM Products;

Concatenate Columns
The following SQL creates an alias named "Address" that combine four columns (Address, PostalCode, City and Country):
Example
SELECT CustomerName, Address + ', ' + PostalCode + ' ' + City + ', ' + Country AS Address
FROM Customers;

The **JOIN** clause is used to combine rows from two or more tables, based on a related column between them.
Here are the different types of JOINs in SQL:
(INNER) JOIN: Returns only rows that have matching values in both tables
LEFT (OUTER) JOIN: Returns all rows from the left table, and only the matched rows from the right table
RIGHT (OUTER) JOIN: Returns all rows from the right table, and only the matched rows from the left table
FULL (OUTER) JOIN: Returns all rows when there is a match in either the left or right table

Look at an order in "Orders" table:
OrderID	CustomerID	OrderDate
10308	2	1996-09-18

Then, look at a customer in the "Customers" table:
CustomerID	CustomerName	ContactName	Country
2	Ana Trujillo Emparedados y helados	Ana Trujillo	Mexico
Here we see that the "CustomerID" column in the "Orders" table refers to the "CustomerID" in the "Customers" table. The relationship between the two tables above is the "CustomerID" column.
Then, we can create the following SQL statement (that contains an INNER JOIN), that selects records that have matching values in both tables:

Example
SELECT Orders.OrderID, Customers.CustomerName, Orders.OrderDate
FROM Orders
INNER JOIN Customers ON Orders.CustomerID=Customers.CustomerID;

The **INNER JOIN** returns only rows that have matching values in both tables.
Tip: You can use just JOIN instead of INNER JOIN, as INNER is the default join type.
Example
Join "Products" and "Categories" with the INNER JOIN keyword:
SELECT ProductID, ProductName, CategoryName
FROM Products
INNER JOIN Categories ON Products.CategoryID = Categories.CategoryID;

++Note: INNER JOIN returns only rows with a match in both tables. This means that if there is a product with no CategoryID, or with a CategoryID not present in the Categories table, that row will not be returned in the result.++

Naming the Columns
It is a good practice to also include the table name when specifying columns in SQL joins:
Example
Add table name in front of column names:
SELECT Products.ProductID, Products.ProductName, Categories.CategoryName
FROM Products
INNER JOIN Categories ON Products.CategoryID = Categories.CategoryID;

The example above works without specifying table names, because none of the specified column names are present in both tables. However, if you add the CategoryID column in the SELECT statement, an error occurs, if you do not specify the table name. This is because the CategoryID column is present in both tables.

**JOIN** and **INNER JOIN** will return the same result.
INNER is the default join type for JOIN, so when you write JOIN the parser actually writes INNER JOIN.
Example
JOIN is the same as INNER JOIN:
SELECT Products.ProductID, Products.ProductName, Categories.CategoryName
FROM Products
JOIN Categories ON Products.CategoryID = Categories.CategoryID;

JOIN Multiple Tables
You can join more than two tables by adding multiple INNER JOIN clauses in your query.
The following SQL selects all orders with customer and shipper information:
Example
SELECT Orders.OrderID, Customers.CustomerName, Shippers.ShipperName
FROM Orders
INNER JOIN Customers ON Orders.CustomerID = Customers.CustomerID
INNER JOIN Shippers ON Orders.ShipperID = Shippers.ShipperID;

SQL LEFT JOIN
The **LEFT JOIN** returns all rows from the left table (table1), and only the matched rows from the right table (table2).
If there is no match in the right table, the result for the columns from the right table will be NULL.
The LEFT JOIN and LEFT OUTER JOIN keywords are equal - the OUTER keyword is optional.

SQL LEFT JOIN Examples
The following SQL returns all customers and their orders, including customers who have not placed any orders:
Example
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
LEFT JOIN Orders ON Customers.CustomerID = Orders.CustomerID
ORDER BY Customers.CustomerName;

++Tip: To find only the customers who have not placed any order, add a WHERE clause to filter for NULL values on the right table:++
Example
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
LEFT JOIN Orders
ON Customers.CustomerID = Orders.CustomerID
WHERE Orders.CustomerID IS NULL;

SQL **RIGHT JOIN**
The RIGHT JOIN returns all rows from the right table (table2), and only the matched rows from the left table (table1).
If there is no match in the left table, the result for the columns from the left table will be NULL.
The RIGHT JOIN and RIGHT OUTER JOIN keywords are equal - the OUTER keyword is optional.

SQL RIGHT JOIN Example
The following SQL will return all employees, and any orders they might have placed:
Example
SELECT Orders.OrderID, Employees.LastName, Employees.FirstName
FROM Orders
RIGHT JOIN Employees ON Orders.EmployeeID = Employees.EmployeeID
ORDER BY Orders.OrderID;

Note: The RIGHT JOIN keyword returns all records from the right table (Employees), even if there are no matches in the left table (Orders).

SQL FULL JOIN
The **FULL JOIN** returns all rows when there is a match in either the left or right table.
If a row in the left table has no match in the right table, the result set includes the left row's data and NULL values for all columns of the right table.
If a row in the right table has no match in the left table, the result set includes the right row's data and NULL values for all columns of the left table.
The FULL JOIN and FULL OUTER JOIN keywords are equal - the OUTER keyword is optional.
++Note: FULL JOIN can potentially return very large result-sets!++

SQL FULL JOIN Example
The following SQL statement selects all customers, and all orders:
Example
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
FULL JOIN Orders
ON Customers.CustomerID = Orders.CustomerID;

Note: FULL JOIN returns all matching records from both tables whether the other table matches or not. So, if there are rows in "Customers" that do not have matches in "Orders", or if there are rows in "Orders" that do not have matches in "Customers", those rows will be listed as well.

A self join is a regular join, but the table is joined with itself.
The following SQL statement matches customers that are from the same city:
Example
SELECT A.CustomerName AS CustomerName1, B.CustomerName AS CustomerName2, A.City
FROM Customers A, Customers B
WHERE A.CustomerID <> B.CustomerID
AND A.City = B.City
ORDER BY A.City;

The SQL **UNION** Operator
The UNION operator is used to combine the result-set of two or more SELECT statements.
The UNION operator automatically removes duplicate rows from the result set.
Requirements for UNION:
Every SELECT statement within UNION must have the same number of columns
The columns must also have similar data types
The columns in every SELECT statement must also be in the same order

The following SQL returns the unique (distinct) countries from both the "Customers" and the "Suppliers" table:
Example
SELECT Country FROM Customers
UNION
SELECT Country FROM Suppliers
ORDER BY Country;

Note: If some customers or suppliers have the same country, each country will only be listed once, because UNION selects only distinct values. Use UNION ALL to also select duplicate values!
Here we add a WHERE clause to only return the unique German cities from both the "Customers" and the "Suppliers" table:
Example
SELECT City, Country FROM Customers
WHERE Country='Germany'
UNION
SELECT City, Country FROM Suppliers
WHERE Country='Germany'
ORDER BY City;

Another UNION Example
The following SQL lists all customers and suppliers:
Example
SELECT 'Customer' AS Type, ContactName, City, Country
FROM Customers
UNION
SELECT 'Supplier', ContactName, City, Country
FROM Suppliers;

Notice the "AS Type" above - it is an alias. Aliases are used to give a column a temporary name. So, here we have created a temporary column named "Type", that list whether the contact person is a "Customer" or a "Supplier".


The SQL UNION ALL Operator
The **UNION ALL** operator is used to combine the result-set of two or more SELECT statements.
The UNION ALL operator includes all rows from each statement, including any duplicates.
Requirements for UNION ALL: 
Every SELECT statement within UNION ALL must have the same number of columns
The columns must also have similar data types
The columns in every SELECT statement must also be in the same order

Note: The column names in the result-set are usually equal to the column names in the first SELECT statement.

SQL UNION ALL Example
The following SQL returns all the countries (also duplicate values) from both the "Customers" and the "Suppliers" table:
Example
SELECT Country FROM Customers
UNION ALL
SELECT Country FROM Suppliers
ORDER BY Country;

SQL UNION ALL With WHERE
Here we add a WHERE clause to return all the German cities from both the "Customers" and the "Suppliers" table:
Example
SELECT City, Country FROM Customers
WHERE Country='Germany'
UNION ALL
SELECT City, Country FROM Suppliers
WHERE Country='Germany'
ORDER BY City;

The SQL GROUP BY Statement
The GROUP BY statement is used to group rows that have the same values into summary rows, like "Find the number of customers in each country".
The GROUP BY statement is almost always used in conjunction with aggregate functions, like COUNT(), MAX(), MIN(), SUM(), AVG(), to perform calculations on each group.

SQL GROUP BY Examples
The following SQL returns the number of customers in each country:
Example
SELECT Country, COUNT(CustomerID) AS [Number of Customers]
FROM Customers
GROUP BY Country;

The following SQL returns the number of customers in each country, sorted from high to low:
Example
SELECT Country, COUNT(CustomerID) AS [Number of Customers]
FROM Customers
GROUP BY Country
ORDER BY COUNT(CustomerID) DESC;

GROUP BY With JOIN Example
The following SQL returns the number of orders sent by each shipper:
Example
SELECT Shippers.ShipperName, COUNT(Orders.OrderID) AS NumberOfOrders
FROM Orders
LEFT JOIN Shippers
ON Orders.ShipperID = Shippers.ShipperID
GROUP BY ShipperName;

The SQL **HAVING** Clause
The HAVING clause is used to filter the results of a GROUP BY query based on aggregate functions.
Unlike the WHERE clause, which filters individual rows before grouping, the HAVING clause filters groups after the aggregation has been performed.

SQL HAVING Examples
The following SQL returns the number of customers in each country - but only include countries with more than 5 customers:
Example
SELECT Country, COUNT(CustomerID) AS [Number of Customers]
FROM Customers
GROUP BY Country
HAVING COUNT(CustomerID) > 5;

The following SQL returns the number of customers in each country, sorted from high to low (and only include countries with more than 5 customers):
Example
SELECT Country, COUNT(CustomerID) AS [Number of Customers]
FROM Customers
GROUP BY Country
HAVING COUNT(CustomerID) > 5
ORDER BY COUNT(CustomerID) DESC;

More HAVING Examples
The following SQL returns the employees that have registered more than 10 orders:
Example
SELECT Employees.LastName, COUNT(Orders.OrderID) AS NumberOfOrders
FROM Orders
INNER JOIN Employees ON Orders.EmployeeID = Employees.EmployeeID
GROUP BY LastName
HAVING COUNT(Orders.OrderID) > 10;

The following SQL returns if the employees "Davolio" or "Fuller" have registered more than 25 orders:
Example

SELECT Employees.LastName, COUNT(Orders.OrderID) AS NumberOfOrders
FROM Orders
INNER JOIN Employees ON Orders.EmployeeID = Employees.EmployeeID
WHERE LastName = 'Davolio' OR LastName = 'Fuller'
GROUP BY LastName
HAVING COUNT(Orders.OrderID) > 25;

The SQL **EXISTS** Operator
The EXISTS operator is used in a WHERE clause to check whether a subquery returns any rows.
The EXISTS operator evaluates to TRUE if the subquery returns at least one row, and FALSE otherwise.
SQL EXISTS Examples
The following SQL checks if any suppliers has a product with a price lower than 10. If the subquery evaluates to TRUE; list the suppliers with a product price less than 10:
Example
SELECT SupplierName
FROM Suppliers
WHERE EXISTS (
  SELECT ProductName
  FROM Products
  WHERE Products.SupplierID = Suppliers.supplierID AND Price < 10
);

The following SQL checks if any suppliers has a product with a price equal to 22. If the subquery evaluates to TRUE; list the suppliers with a product price equal to 22:
Example
SELECT SupplierName
FROM Suppliers
WHERE EXISTS (
  SELECT ProductName
  FROM Products
  WHERE Products.SupplierID = Suppliers.supplierID AND Price = 22
);

The SQL **ANY** Operator
The ANY operator is used to compare a value to every value returned by a subquery.
The ANY operator evaluates to TRUE if at least one value in the subquery result-set meet the condition.
SQL ANY Examples
The following SQL returns the ProductName if it finds ANY records in the "OrderDetails" table that has Quantity equal to 10 (this will return TRUE because the Quantity column has some values of 10):
Example
SELECT ProductName FROM Products
WHERE ProductID = ANY (
  SELECT ProductID
  FROM OrderDetails
  WHERE Quantity = 10
);

The following SQL returns the ProductName if it finds ANY records in the "OrderDetails" table that has Quantity larger than 99 (this will return TRUE because the Quantity column has some values larger than 99):
Example
SELECT ProductName FROM Products
WHERE ProductID = ANY (
  SELECT ProductID
  FROM OrderDetails
  WHERE Quantity > 99
);
The following SQL returns the ProductName if it finds ANY records in the "OrderDetails" table that has Quantity larger than 1000 (this will return FALSE because the Quantity column has no values larger than 1000):
Example
SELECT ProductName FROM Products
WHERE ProductID = ANY (
  SELECT ProductID
  FROM OrderDetails
  WHERE Quantity > 1000
);

The SQL **ALL** Operator
The ALL operator is used to compare a value to every value returned by a subquery.
The ALL operator evaluates to TRUE if every value in the subquery result-set meet the condition.
The ALL operator is typically used with WHERE and HAVING statements.

Note: The operator must be a standard comparison operator (=, <>, !=, >, >=, <, or <=).
SQL ALL Example
The following SQL returns the ProductName if ALL the records in the "OrderDetails" table has Quantity equal to 10. This will of course return FALSE because the Quantity column has many different values (not only the value of 10):

Example
SELECT ProductName
FROM Products
WHERE ProductID = ALL (
  SELECT ProductID
  FROM OrderDetails
  WHERE Quantity = 10
);

The SQL **SELECT INTO** Statement
The SELECT INTO statement is used to create a new table and fill it with data from an existing table.
The SELECT INTO statement is useful for creating backups or for creating a temporary table for analysis.
Note: The new table will be created with the same column names and data types as defined in the source table. However, primary keys, indexes, or NOT NULL constraints are not automatically transferred.

SQL SELECT INTO Examples
The following SQL creates a backup copy of the "Customers" table:
SELECT * INTO CustomersBackup2026
FROM Customers;

The following SQL creates a backup copy of the "Customers" table in another database ('Backup.mdb'):
SELECT * INTO CustomersBackup2026 IN 'Backup.mdb'
FROM Customers;

The following SQL copies only a few columns from the "Customers" table into a new table:
SELECT CustomerName, ContactName INTO Customers2
FROM Customers;

The following SQL copies only the customers from USA in the "Customers" table, into a new table:
SELECT * INTO US_Customers
FROM Customers
WHERE Country = 'USA';

The following SQL copies data from more than one table into a new table:
SELECT Customers.CustomerName, Orders.OrderID INTO CustomersOrder
FROM Customers
LEFT JOIN Orders ON Customers.CustomerID = Orders.CustomerID;
Tip: SELECT INTO can also be used to create a new, empty table using the schema of another. Just add a WHERE clause that causes the query to return no data:

SELECT * INTO newtable
FROM sourcetable
WHERE 1 = 0;

The SQL **INSERT INTO** SELECT Statement
The INSERT INTO SELECT statement is used to copy data from an existing table and insert it into another existing table.
The INSERT INTO SELECT statement requires that the data types in source and target tables match.
Note: The existing records in the target table are unaffected.
Note: If you omit the column names, the number and order of columns in the source and target tables must be exactly the same!

SQL INSERT INTO SELECT Examples
Example
Copy "Suppliers" into "Customers" (the columns that are not filled with data, will contain NULL):
INSERT INTO Customers (CustomerName, City, Country)
SELECT SupplierName, City, Country FROM Suppliers;

Example
Copy "Suppliers" into "Customers" (copy all columns):
INSERT INTO Customers
SELECT * FROM Suppliers;

Example
Copy only the German suppliers into "Customers":
INSERT INTO Customers (CustomerName, City, Country)
SELECT SupplierName, City, Country FROM Suppliers
WHERE Country='Germany';

The SQL **CASE** Expression
The CASE expression is used to define different results based on specified conditions in an SQL statement.
The CASE expression goes through the conditions and stops at the first match (like an if-then-else statement). So, once a condition is true, it will stop processing and return the result. If no conditions are true, it returns the value in the ELSE clause. If there is no ELSE clause and no conditions are true, it returns NULL.

SQL CASE Example
Here we use the CASE expression to categorize data (Price) and we create a new column (PriceCategory) that shows in which price category each product is:
Example
SELECT ProductName, Price,
CASE
  WHEN Price < 20 THEN 'Low Cost'
  WHEN Price BETWEEN 20 AND 50 THEN 'Medium Cost'
  ELSE 'High Cost'
END AS PriceCategory
FROM Products;

SQL **COALESCE()**, **IFNULL()**, **ISNULL()**, and **NVL()** Functions
Operations involving NULL values can sometimes lead to unexpected results.
SQL has some built-in functions to handle NULL values, and the most common functions are:
**COALESCE()** - The preferred standard. (Works in MySQL, SQL Server and Oracle)
**IFNULL()** - (MySQL)
**ISNULL()** - (SQL Server)
**NVL()** - (Oracle)
**IsNull()** - (MS Access)
Note: A NULL value represents an unknown or missing data in a database field. It is not a value itself, but a placeholder to indicate the absence of data.

The **COALESCE()** Function
The COALESCE() function is the preferred standard for handling potential NULL values.
The COALESCE() function returns the first non-NULL value in a list of values.
The COALESCE() function works in MySQL, SQL Server, and Oracle (not in MS Access).

Here we use the COALESCE() function to replace NULL values with 0:
SELECT ProductName, Price * (InStock + COALESCE(InOrder, 0))
FROM Products;

The IFNULL() Function (MySQL)
The MySQL IFNULL() function replaces NULL with a specified value.
Syntax
IFNULL(expr, alt)
Here we replace NULL values with 0:
SELECT ProductName, Price * (InStock + IFNULL(InOrder, 0))
FROM Products;

The ISNULL() Function (SQL Server)
The SQL Server ISNULL() function replaces NULL with a specified value.
Syntax
ISNULL(expr, alt)
Here we replace NULL values with 0:
SELECT ProductName, Price * (InStock + ISNULL(InOrder, 0))
FROM Products;

The NVL() Function (Oracle)
The Oracle NVL() function replaces NULL with a specified value.
Syntax
NVL(expr, alt)
Here we replace NULL values with 0:
SELECT ProductName, Price * (InStock + NVL(InOrder, 0))
FROM Products;

The IsNull() Function (MS Access)
The MS Access IsNull() function returns TRUE if the expression is NULL, otherwise FALSE.
Syntax
IsNull(expr)
The MS Access IIf() function returns one of two parts, depending on the evaluation of the expression.
Syntax
IIf(expr, truepart, falsepart)
expr - Required. The expression to evaluate
truepart - Value to return if expr is True
falsepart - Value to return if expr is False
Here we replace NULL values with 0:

SELECT ProductName, Price * (InStock + IIf(IsNull(InOrder), 0, InOrder))
FROM Products;

What is a Stored Procedure?
A stored procedure is a precompiled SQL code that can be saved and reused.

If you have an SQL query that you write over and over again, save it as a stored procedure, and then just call it to execute it.

A stored procedure can also have parameters, so it can act based on the parameter value(s) that is passed.

Key Benefits of Stored Procedures
Stored procedures are widely used in database management, and have the following benefits:

Code Reusability - The same procedure can be called from various applications
Improved Performance - Stored procedures are precompiled and runs faster
Database Security - You can set users permission to run a specific procedure (limits direct access to tables)
Easy Maintenance - When updating a procedure, it automatically updates all its use

Stored Procedure Syntax (SQL Server)
To create a stored procedure, use the CREATE PROCEDURE statement:

CREATE PROCEDURE procedure_name
  @param1 datatype,
  @param2 datatype
AS
BEGIN
  -- SQL_statements to be executed
  SELECT column1, column2
  FROM table_name
  WHERE columnN = @paramN;
END;
Tip: To see the syntax for MySQL database, look at MySQL Stored Procedures.

Execute a Stored Procedure
To run a stored procedure, use the EXEC statement:

EXEC procedure_name @param1 = 'value1', @param2 = 'value2';

Drop a Stored Procedure
To delete a stored procedure, use the DROP PROCEDURE statement:

DROP PROCEDURE procedure_name;
Tip: To ensure that DROP PROCEDURE does not return an error, if the procedure is missing, add the IF EXISTS clause:

DROP PROCEDURE IF EXISTS procedure_name;

Stored Procedure Example
The following SQL creates a stored procedure named "GetCustomersByCity" that can be used to select Customers from a particular City in the "Customers" table:

Example
CREATE PROCEDURE GetCustomersByCity
  @City nvarchar(50)
AS
BEGIN
  SELECT * FROM Customers
  WHERE City = @City;
END;
Here we execute the stored procedure by passing a city ('London') as a parameter, and the stored procedure returns the relevant details from the "Customers" table:

Example
EXEC GetCustomersByCity @City = 'London';

Stored Procedure With Multiple Parameters
Adding multiple parameters is easy. Just list each parameter and the data type separated by a comma as shown below.

The following SQL creates a stored procedure that selects Customers from a particular City with a particular PostalCode from the "Customers" table:

Example
CREATE PROCEDURE GetCustomersByCity
  @City nvarchar(50),
  @PostalCode nvarchar(10)
AS
BEGIN
  SELECT * FROM Customers
  WHERE City = @City AND PostalCode = @PostalCode;
END;
Execute the stored procedure above as follows:

Example
EXEC GetCustomersByCity @City = 'London', @PostalCode = 'WA1 1DP';

SQL Comments
Comments are used to explain SQL code, or to temporarily prevent execution of SQL code (for debugging).

Comments are ignored by the database engine.

SQL supports single-line comments --, and multi-line comments /* */.

Note: Comments are not supported in Microsoft Access databases.

SQL Single-line Comments
Single-line comments start with -- and continue to the end of line.

Any text after -- and to the end of the line will be ignored.

The following example uses a single-line comment as an explanation:

SQL Single-line Comments
Single-line comments start with -- and continue to the end of line.

Any text after -- and to the end of the line will be ignored.

The following example uses a single-line comment as an explanation:

Example
-- Selects all German customers
SELECT * FROM Customers
WHERE Country = 'Germany';
The following example uses a single-line comment to comment away the end of a line:

Example
SELECT * FROM Customers -- WHERE City='Berlin';

The following example uses a single-line comment to temporarily prevent execution of an SQL statement:

Example
-- SELECT * FROM Customers;
SELECT * FROM Products;

SQL Multi-line Comments
Multi-line comments start with /* and end with */.

Any text between /* and */ will be ignored.

The following example uses a multi-line comment as an explanation:

Example
/* Selects all German customers
from Berlin */
SELECT * FROM Customers
WHERE Country = 'Germany' AND City = 'Berlin';
The following example uses a multi-line comment to ignore many SQL statements:

Example
/* SELECT * FROM Customers;
SELECT * FROM Products;
SELECT * FROM Orders;
SELECT * FROM Categories; */
SELECT * FROM Suppliers;
To ignore just a part of an SQL code, you can also use multi-line comment:

Example
SELECT CustomerName, /*City,*/ Country FROM Customers;
The following example uses a multi-line comment to ignore part of an SQL statement:

Example
SELECT * FROM Customers WHERE (CustomerName LIKE 'L%'
OR CustomerName LIKE 'R%' /*OR CustomerName LIKE 'S%'
OR CustomerName LIKE 'T%'*/ OR CustomerName LIKE 'W%')
AND Country='USA'
ORDER BY CustomerName;

SQL Operators
SQL operators are keywords and symbols used to perform operations with data values.

SQL operators are used in SQL statements like SELECT, WHERE, LIKE, etc.

SQL operators is categorized into the following types:

Arithmetic operators
Comparison operators
Compound operators
Bitwise operators
Logical operators

SQL Arithmetic Operators
Operator	Description
+	        Addition	
-	        Subtraction	
*	        Multiplication	
/	        Division	
%	        Modulus

SQL Comparison Operators
Operator	Description	
=	          Equal to	
>	          Greater than	
<	          Less than	
>=	        Greater than or equal to	
<=	        Less than or equal to	
<>	        Not equal to

SQL Compound Operators
Operator	Description
+=	      Add equals
-=	      Subtract equals
*=	      Multiply equals
/=	      Divide equals
%=	      Modulo equals
&=	      Bitwise AND equals
^=	      Bitwise exclusive equals
|*=	      Bitwise OR equals

SQL Bitwise Operators
Operator	Description
&	        Bitwise AND
|	        Bitwise OR
^	        Bitwise exclusive OR
~	        Bitwise NOT

SQL Logical Operators
Operator	      Description

ALL	           TRUE if all of the subquery values meet the condition	
AND	           TRUE if all the conditions separated by AND is TRUE	
ANY	           TRUE if any of the subquery values meet the condition	
BETWEEN	       TRUE if the operand is within the range of comparisons	
EXISTS	       TRUE if the subquery returns one or more records	
IN	           TRUE if the operand is equal to one of a list of expressions	
LIKE	         TRUE if the operand matches a pattern	
NOT	           Displays a record if the condition(s) is NOT TRUE	
OR	           TRUE if any of the conditions separated by OR is TRUE	
SOME	         TRUE if any of the subquery values meet the condition

The SQL **CREATE DATABASE** Statement
The **CREATE DATABASE** statement is used to create a new SQL database.

Tip: You need administrative privileges to create a new database.

Syntax
CREATE DATABASE database_name;

CREATE DATABASE Example
The following SQL statement creates a database called "testDB":

Example
CREATE DATABASE testDB;

Show Databases
Once a database is created, you can check it in the list of databases with the following SQL command:

Syntax for SQL Server
SELECT name FROM sys.databases;

Syntax for MySQL
SHOW DATABASES;

The SQL **DROP DATABASE** Statement
The DROP DATABASE statement is used to permanently delete an existing SQL database.

Note: Be careful before dropping a database! Dropping a database deletes the database and all its content (tables, views, stored procedures, and data)!
Syntax
DROP DATABASE databasename;
Tip: You need administrative privileges to drop a database.

DROP DATABASE Example
The following SQL statement drops an existing database named "testDB":

Example
DROP DATABASE testDB;

Tip: Once a database is dropped, you can check that it is removed from the list of databases with: SHOW DATABASES; (MySQL) or SELECT name FROM sys.databases; (SQL Server).

The **BACKUP DATABASE** Statement
The BACKUP DATABASE statement is used in SQL Server to create a full backup of an existing SQL database.

Syntax
BACKUP DATABASE databasename
TO DISK = 'filepath';

BACKUP DATABASE Example
The following SQL creates a full backup of the existing database "testDB" to the D drive:

ExampleGet your own SQL Server
BACKUP DATABASE testDB
TO DISK = 'D:\backups\testDB.bak';

Tip: Always place the backup database in a different drive than the original database! If you get a disk crash, you will not lose your backup file along with the database.

The BACKUP WITH DIFFERENTIAL Statement
A differential backup only captures the data that has changed since the last full backup.

A differential backup requires at least one prior full backup!

Syntax
BACKUP DATABASE databasename
TO DISK = 'filepath'
WITH DIFFERENTIAL;

BACKUP WITH DIFFERENTIAL Example
The following SQL creates a differential backup of the database "testDB":

Example
BACKUP DATABASE testDB
TO DISK = 'D:\backups\testDB.bak'
WITH DIFFERENTIAL;

Tip: A differential backup reduces the backup time (since only the changes are backed up).

The SQL **CREATE TABLE** Statement
The CREATE TABLE statement is used to create a new table in a database.

Syntax
CREATE TABLE table_name (
  column1 datatype constraint,
  column2 datatype constraint,
  column3 datatype constraint,
  ....
);
The table_name parameter specifies the name of the new table.

The column1, column2, ... parameters specify the names of the columns within the table.

The datatype parameter specifies the data type of each column (e.g. varchar, int, date, etc.).

The constraint parameter is optional, and specifies rules for data integrity (e.g. primary key, not null, etc.).

CREATE TABLE Example
The following example creates a table named "Persons" with five columns:

Example
CREATE TABLE Persons (
  PersonID int PRIMARY KEY,
  LastName varchar(255) NOT NULL,
  FirstName varchar(255),
  Address varchar(255),
  City varchar(255)
);

Example Explained:
PersonID - This column is of type integer (int). This is also the PRIMARY KEY field, that uniquely identifies each row.
LastName - This column is a variable-length character string with a maximum length of 255 characters (varchar(255)). NOT NULL specifies that this column cannot be empty.
FirstName, Address, City - These columns are also variable-length character strings with a maximum length of 255 characters (varchar(255)). These columns allow NULL values by default.
Tip: The empty "Persons" table can now be filled with data, with the SQL INSERT INTO statement.

Create New Table From Existing Table
The CREATE TABLE statement can also be used to create a new table that copies some/all data from an existing table.

If you create a new table from an existing table, the new table will be filled with the values from the existing table.

Syntax
CREATE TABLE new_table AS
SELECT column1, column2,...
FROM existing_table
WHERE ....;

The following SQL creates a new table called "GermanCustomers" (which is a copy of the "Customers" table): 

Example
CREATE TABLE GermanCustomers AS
SELECT * FROM Customers
WHERE Country = 'Germany';

The SQL **DROP TABLE** Statement
The DROP TABLE statement is used to permanently delete an existing table in a database.

Note: Be careful before dropping a table! Dropping a table deletes the entire table and all its content!

To prevent an error from occur (if the table does not exists), it is a good practice to add the IF EXISTS clause:

DROP TABLE IF EXISTS table_name;
Note: In most databases you cannot drop a table that is referenced by a foreign key constraint in another table. To solve this, you must remove the foreign key constraint or drop the dependent table.

DROP TABLE Example
The following SQL statement drops the "Shippers" table:

Example
DROP TABLE IF EXISTS Shippers;

SQL TRUNCATE TABLE
The TRUNCATE TABLE statement is used to delete all the records in a table, but it keeps the table structure, columns and constraints.

Syntax
TRUNCATE TABLE table_name;

SQL **ALTER TABLE** Statement
The ALTER TABLE statement is used to add, delete, or modify columns in an existing table.

The ALTER TABLE statement is also used to add and drop various constraints on an existing table.

Common ALTER TABLE operations are:

Add column - Adds a new column to a table
Drop column - Deletes a column in a table
Rename column - Renames a column
Modify column - Changes the data type, size, or constraints of a column
Add constraint - Adds a new constraint
Rename table - Renames a table

ALTER TABLE - ADD Column
To add a column in a table, use the following syntax:

Syntax
ALTER TABLE table_name
ADD column_name datatype;
The following SQL adds an "Email" column to the "Customers" table:

ExampleGet your own SQL Server
ALTER TABLE Customers
ADD Email varchar(255);

ALTER TABLE - DROP COLUMN
To delete a column in a table, use the following syntax (notice that some database systems don't allow deleting a column):

Syntax
ALTER TABLE table_name
DROP COLUMN column_name;

The following SQL deletes the "Email" column from the "Customers" table:

Example
ALTER TABLE Customers
DROP COLUMN Email;

ALTER TABLE - RENAME COLUMN
To rename a column in a table, use the following syntax:

Syntax
ALTER TABLE table_name
RENAME COLUMN old_name to new_name;
To rename a column in a table in SQL Server, use the following syntax:

Syntax for SQL Server:
EXEC sp_rename 'table_name.old_name', 'new_name', 'COLUMN';

ALTER TABLE - MODIFY Datatype
To modify the data type, size or constraints of a column in a table, use the following syntax:

Syntax for SQL Server / MS Access:
ALTER TABLE table_name
ALTER COLUMN column_name new_datatype constraint;

Syntax for MySQL / Oracle:
ALTER TABLE table_name
MODIFY column_name new_datatype constraint;

The following SQL modifies the size of the "Email" column to varchar(100), and we also add a NOT NULL constraint:

Example
ALTER TABLE Customers
MODIFY Email varchar(100) NOT NULL;

ALTER TABLE - ADD CONSTRAINT
To add a constraint to an existing table, use the following syntax:

Syntax
ALTER TABLE table_name
ADD CONSTRAINT constraint_name constraint_definition;

The following SQL adds a constraint named "CHK_Age" that is a CHECK constraint that ensures that the "Age" column has a value of 18 and above:

Example
ALTER TABLE Members
ADD CONSTRAINT CHK_Age CHECK (Age >= 18);

ALTER TABLE - Rename table
To rename a table, use the following syntax:

Syntax
ALTER TABLE table_name
RENAME TO new_table_name;

The following SQL renames the "Customers" table to "Clients":

Example
ALTER TABLE Customers
RENAME TO Clients;

QL ALTER TABLE Example
Assume we have a "Persons" table, that looks like this:

ID	LastName	FirstName	Address	City
1	Hansen	Ola	Timoteivn 10	Sandnes
2	Svendson	Tove	Borgvn 23	Sandnes
3	Pettersen	Kari	Storgt 20	Stavanger
Now we want to add a column named "DateOfBirth" in the "Persons" table.

We use the following SQL statement:
Example
ALTER TABLE Persons
ADD DateOfBirth date;

Notice that the new column, "DateOfBirth", is of type date and is going to hold a date. The data type specifies what type of data the column can hold.

The "Persons" table will now look like this:

ID	LastName	FirstName	Address	City	DateOfBirth
1	Hansen	Ola	Timoteivn 10	Sandnes	 
2	Svendson	Tove	Borgvn 23	Sandnes	 
3	Pettersen	Kari	Storgt 20	Stavanger	 

Change Data Type Example
Now we want to change the data type of the column named "DateOfBirth" in the "Persons" table.

We use the following SQL statement:
Example
ALTER TABLE Persons
ALTER COLUMN DateOfBirth year;
Notice that the "DateOfBirth" column is now of type year and is going to hold a year in a two- or four-digit format.

DROP COLUMN Example
Next, we want to delete the column named "DateOfBirth" in the "Persons" table.

We use the following SQL statement:
Example
ALTER TABLE Persons
DROP COLUMN DateOfBirth;

SQL Constraints
SQL constraints are rules for data in a table.

Constraints are used to prevent insertion of invalid data in a table, and ensures the accuracy and reliability of the data in the table. If there is any violation between the constraint and the data action, the action is aborted.

Constraints can be specified in two ways:

When a table is created (through the CREATE TABLE statement)
After a table is created (through the ALTER TABLE statement)

SQL Constraint Types
The following constraints are commonly used in SQL:

NOT NULL - Ensures that a column cannot have a NULL value
UNIQUE - Ensures that all values in a column are unique
PRIMARY KEY - Uniquely identifies each row in a table (a combination of a NOT NULL and UNIQUE)
FOREIGN KEY - Establishes a link between data in two tables, and prevents action that will destroy the link between them
CHECK - Ensures that the values in a column satisfies a specific condition
DEFAULT - Sets a default value for a column if no value is specified
CREATE INDEX - Creates indexes on columns to retrieve data from the database faster

SQL **NOT NULL** Constraint
The NOT NULL constraint enforces a column to NOT accept NULL values. This enforces a field to always contain a value, which means that you cannot insert a new record, or update a record without adding a value to this field.

By default, a column can hold NULL values.

NOT NULL on CREATE TABLE
To define a NOT NULL constraint when creating a table, add NOT NULL after the data type of the column name.

The following SQL creates a "Persons" table, and ensures that the "ID", "LastName", and "FirstName" columns cannot accept NULL values:

Example
CREATE TABLE Persons (
    ID int NOT NULL,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255) NOT NULL,
    Age int
);

NOT NULL on ALTER TABLE
To define a NOT NULL constraint on an existing table, use ALTER TABLE and add NOT NULL after the data type of the column name.

The following SQL adds a NOT NULL constraint on the "Age" column, after the "Persons" table is already created:

Syntax for SQL Server / MS Access:
ALTER TABLE Persons
ALTER COLUMN Age int NOT NULL;

Syntax for My SQL:
ALTER TABLE Persons
MODIFY COLUMN Age int NOT NULL;

Syntax for Oracle 10G+:
ALTER TABLE Persons
MODIFY Age int NOT NULL;

Remove a NOT NULL Constraint
To remove a NOT NULL constraint from a column (to let the column accept NULL values again), use the following syntax:

Syntax for SQL Server / MS Access:
ALTER TABLE Persons
ALTER COLUMN Age int NULL;

Syntax for My SQL:
ALTER TABLE Persons
MODIFY COLUMN Age int NULL;

Synatx for Oracle 10G+:
ALTER TABLE Persons
MODIFY Age int NULL;

SQL **UNIQUE** Constraint
The UNIQUE constraint ensures that all values in a column are unique.

Both the UNIQUE and PRIMARY KEY constraints provide a guarantee for uniqueness for a column or set of columns. However, you can have many UNIQUE constraints per table, but only one PRIMARY KEY constraint per table.

UNIQUE Constraint on CREATE TABLE
The following SQL defines a UNIQUE constraint for the "ID" column upon creation of the "Persons" table:

SQL Server / Oracle / MS Access:
CREATE TABLE Persons (
    ID int NOT NULL UNIQUE,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255),
    Age int
);

MySQL:
CREATE TABLE Persons (
    ID int NOT NULL,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255),
    Age int,
    UNIQUE (ID)
);

Naming a Unique Constraint
To name a UNIQUE constraint, and to define a UNIQUE constraint on multiple columns, use the following SQL syntax:

CREATE TABLE Persons (
    ID int NOT NULL,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255),
    Age int,
    CONSTRAINT UC_Person UNIQUE (ID,LastName)
);

UNIQUE Constraint on ALTER TABLE
To create a UNIQUE constraint on the "ID" column when the table is already created, use the following SQL syntax:

ALTER TABLE Persons
ADD UNIQUE (ID);

Naming a Unique Constraint
To name a UNIQUE constraint, and to define a UNIQUE constraint on multiple columns, use the following SQL syntax:

ALTER TABLE Persons
ADD CONSTRAINT UC_Person UNIQUE (ID,LastName);

Drop a UNIQUE Constraint
To drop a UNIQUE constraint, use the following SQL:

MySQL:
ALTER TABLE Persons
DROP INDEX UC_Person;

SQL Server / Oracle / MS Access:
ALTER TABLE Persons
DROP CONSTRAINT UC_Person;

SQL **PRIMARY KEY** Constraint
The PRIMARY KEY constraint uniquely identifies each record in a database table.

A PRIMARY KEY constraint ensures unique values, and cannot contain NULL values (it is a combination of both a UNIQUE constraint and a NOT NULL constraint).

A table can have only ONE PRIMARY KEY constraint. The primary key can either be a single column, or a combination of columns.

Tip: The primary key is the target for FOREIGN KEY constraints in other tables (which enforces referential integrity between data in two tables).

PRIMARY KEY on CREATE TABLE
The following SQL creates a PRIMARY KEY on the "ID" column upon creation of the "Persons" table:

CREATE TABLE Persons (
    ID int PRIMARY KEY,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255),
    Age int
);

PRIMARY KEY on Multiple Columns
To define an un-named PRIMARY KEY constraint on multiple columns, use the following SQL syntax:

CREATE TABLE Persons (
    ID int,
    LastName varchar(255),
 FirstName varchar(255),
    Age int,
    PRIMARY KEY (ID, LastName)
);

Note: In the example above, the PRIMARY KEY value is made up of two columns (ID + LastName).

To define a named PRIMARY KEY constraint on multiple columns, use the following SQL syntax:
CREATE TABLE Persons (
    ID int,
    LastName varchar(255),
    FirstName varchar(255),
    Age int,
    CONSTRAINT PK_Person PRIMARY KEY (ID, LastName)
);

Note: In the example above, the PRIMARY KEY is named "PK_Person", and the value is made up of two columns (ID + LastName).

PRIMARY KEY on ALTER TABLE
To create a PRIMARY KEY constraint on the "ID" column when the table already has been created, use the following SQL:

ALTER TABLE Persons
ADD PRIMARY KEY (ID);

PRIMARY KEY on Multiple Columns
To define a named PRIMARY KEY constraint on multiple columns, use the following SQL syntax:

ALTER TABLE Persons
ADD CONSTRAINT PK_Person PRIMARY KEY (ID, LastName);

Note: When using ALTER TABLE to add a primary key, the primary key column(s) must have been declared with NOT NULL upon creation of the table.

Drop a PRIMARY KEY Constraint
To drop a PRIMARY KEY constraint, use the following SQL:

SQL Server / Oracle / MS Access:
ALTER TABLE Persons
DROP CONSTRAINT PK_Person;

MySQL:
ALTER TABLE Persons
DROP PRIMARY KEY;

SQL **FOREIGN KEY** Constraint

The FOREIGN KEY constraint establishes a link between two tables, and prevents action that will destroy the link between them.
A FOREIGN KEY is a column in a table that refers to the PRIMARY KEY in another table.

The table with the foreign key column is called the child table, and the table with the primary key column is called the referenced or parent table.
The FOREIGN KEY constraint prevents invalid data from being inserted into the foreign key column (in the child table), because the value has to exist in the parent table.

The FOREIGN KEY constraint also prevents you from deleting a record in the parent table, if related rows still exist in the child table. 

Assume we have two tables:

Persons Table

PersonID 	LastName 	FirstName 	Age

1 	Hansen 	Ola 	30

2 	Svendson 	Tove 	23


Orders Table

OrderID 	OrderNumber 	PersonID

3 	22456 	2

4 	24562 	1


Here we see that the "PersonID" column in the "Orders" table points to the "PersonID" column in the "Persons" table.

The "PersonID" column in the "Persons" table is the PRIMARY KEY in the "Persons" table.

The "PersonID" column in the "Orders" table is the FOREIGN KEY in the "Orders" table.

FOREIGN KEY on CREATE TABLE

The following SQL creates a FOREIGN KEY constraint on the "PersonID" column upon creation of the "Orders" table:

CREATE TABLE Orders (
    OrderID int PRIMARY KEY,
    OrderNumber int NOT NULL,
    PersonID int,
    CONSTRAINT fk_Person
    FOREIGN KEY (PersonID)
    REFERENCES Persons(PersonID)
); 

FOREIGN KEY on ALTER TABLE

To create a FOREIGN KEY constraint on the "PersonID" column after the "Orders" table is created, use the following SQL:

ALTER TABLE Orders
ADD CONSTRAINT fk_Person
FOREIGN KEY (PersonID)
REFERENCES Persons(PersonID); 

Drop a FOREIGN KEY Constraint

To drop a FOREIGN KEY constraint, use the following SQL:
SQL Server / Oracle / MS Access:

ALTER TABLE Orders
DROP CONSTRAINT fk_Person; 

MySQL:
ALTER TABLE Orders
DROP FOREIGN KEY fk_Person; 

SQL CHECK Constraint

The CHECK constraint is used to ensure that the values in a column satisfies a specific condition.
The CHECK constraint evaluates the data to TRUE or FALSE. If the data evaluates to TRUE, the operation is ok. If the data evaluates to FALSE, the entire INSERT or UPDATE operation is aborted, and an error is raised.

CHECK Constraint on CREATE TABLE

The following SQL creates a CHECK constraint on the "Age" column upon creation of the "Persons" table.

Here, the CHECK constraint ensures that the "Age" column must have a value of 18, or above:
CREATE TABLE Persons (
    ID int PRIMARY KEY,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255),
    Age int CHECK (Age >= 18)
);

Naming a CHECK Constraint

To name a CHECK constraint, and to define a CHECK constraint on multiple columns, use the following SQL syntax:

CREATE TABLE Persons (
    ID int PRIMARY KEY,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255),
    Age int,
    City varchar(255),
    CONSTRAINT chk_PersonAge CHECK (Age >= 18 AND City = 'Sandnes')
); 

CHECK Constraint on ALTER TABLE

To create a CHECK constraint on the "Age" column when the table is already created, use the following SQL:

ALTER TABLE Persons
ADD CHECK (Age >= 18); 

Naming a CHECK Constraint
To name a CHECK constraint, and to define a CHECK constraint on multiple columns, use the following SQL syntax:

CREATE TABLE Persons (
    ID int PRIMARY KEY,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255),
    Age int,
    City varchar(255),
    CONSTRAINT chk_PersonAge CHECK (Age >= 18 AND City = 'Sandnes')
);

CHECK Constraint on ALTER TABLE
To create a CHECK constraint on the "Age" column when the table is already created, use the following SQL:

ALTER TABLE Persons
ADD CHECK (Age >= 18);

Naming a CHECK Constraint

To name a CHECK constraint, and to define a CHECK constraint on multiple columns, use the following SQL syntax:

ALTER TABLE Persons
ADD CONSTRAINT chk_PersonAge CHECK (Age >= 18 AND City = 'Sandnes');

Drop a CHECK Constraint
To drop a CHECK constraint, use the following SQL:

SQL Server / Oracle / MS Access:
ALTER TABLE Persons
DROP CONSTRAINT chk_PersonAge;

MySQL:
ALTER TABLE Persons
DROP CHECK chk_PersonAge;

SQL DEFAULT Constraint

The DEFAULT constraint is used to automatically insert a default value for a column, if no value is specified.

The default value will be added to all new records (if no other value is specified).

DEFAULT Constraint on CREATE TABLE

The following SQL sets a DEFAULT value for the "City" column upon creation of the "Persons" table:

CREATE TABLE Persons (
    ID int PRIMARY KEY,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255),
    Age int,
    City varchar(255) DEFAULT 'Sandnes'
); 

The DEFAULT constraint can also be used to insert system values, by using functions like CURRENT_DATE() to insert the current date:

MySQL:

CREATE TABLE Orders (
    ID int PRIMARY KEY,
    OrderNumber int NOT NULL,
    OrderDate date DEFAULT CURRENT_DATE()
); 

SQL Server:

To achieve the same result in SQL Server use the following SQL (to insert the current date): 

CREATE TABLE Orders (
    ID int PRIMARY KEY,
    OrderNumber int NOT NULL,
    OrderDate date DEFAULT CAST(GETDATE() AS date)
); 

DEFAULT Constraint on ALTER TABLE

The following SQL sets a DEFAULT value for the "City" column upon creation of the "Persons" table:

CREATE TABLE Persons (
     ID int PRIMARY KEY,
     LastName varchar(255) NOT NULL,
     FirstName varchar(255),
     Age int,
     City varchar(255) DEFAULT 'Sandnes'
 ); 

The DEFAULT constraint can also be used to insert system values, by using functions like CURRENT_DATE() to insert the current date:

MySQL:

CREATE TABLE Orders (
    ID int PRIMARY KEY,
    OrderNumber int NOT NULL,
    OrderDate date DEFAULT CURRENT_DATE()
); 

SQL Server:
To achieve the same result in SQL Server use the following SQL (to insert the current date): 

 CREATE TABLE Orders (
     ID int PRIMARY KEY,
     OrderNumber int NOT NULL,
     OrderDate date DEFAULT CAST(GETDATE() AS date)
); 

DEFAULT Constraint on ALTER TABLE

To define a DEFAULT constraint on the "City" column when the table is already created, use the following SQL:

MySQL:

ALTER TABLE Persons
 ALTER City SET DEFAULT 'Sandnes'; 

SQL Server:

ALTER TABLE Persons
ADD CONSTRAINT df_City DEFAULT 'Sandnes' FOR City; 

MS Access:

ALTER TABLE Persons
ALTER COLUMN City SET DEFAULT 'Sandnes'; 

Oracle:

ALTER TABLE Persons
MODIFY City DEFAULT 'Sandnes'; 

Drop a DEFAULT Constraint

To drop a DEFAULT constraint, use the following SQL:

MySQL:

ALTER TABLE Persons
ALTER City DROP DEFAULT; 

SQL Server:

ALTER TABLE Persons
DROP CONSTRAINT df_City; 

MS Access:

ALTER TABLE Persons
ALTER COLUMN City DROP DEFAULT;

Oracle:

ALTER TABLE Persons
MODIFY (City DEFAULT NULL);

SQL **CREATE INDEX** Statement

The CREATE INDEX statement is used to create indexes on tables in databases, to speed up data retrieval.

The users cannot see the indexes, they are just used to speed up searches/queries.

**Note**: Updating tables with indexes are more time-consuming than tables without indexes (because the indexes must also be updated). So, only create indexes on columns that are frequently searched against.

**Types of Indexes: Non-unique and Unique**

There are two types of indexes:

CREATE INDEX - Creates a non-unique index (duplicate values are allowed)

CREATE UNIQUE INDEX - Creates a unique index (duplicate values are not allowed)

CREATE INDEX Syntax

CREATE INDEX index_name
ON table_name (column1, column2, ...); 

CREATE UNIQUE INDEX Syntax

CREATE UNIQUE INDEX index_name
ON table_name (column1, column2, ...); 

Note: The syntax for creating indexes varies among different databases. Check the syntax for creating indexes in your database!

CREATE INDEX Example

The following SQL creates a non-unique index named "idx_lastname" on the "LastName" column in the "Persons" table:

CREATE INDEX idx_lastname
ON Persons (LastName); 

If you want to create an index on a combination of columns, you can list the column names within the parentheses, separated by commas:

CREATE INDEX idx_lname_fname
ON Persons (LastName, FirstName);

DROP INDEX Statement

The DROP INDEX statement is used to remove an index.

SQL Server:

DROP INDEX table_name.index_name;

MySQL:

ALTER TABLE table_name
DROP INDEX index_name;

MS Access:

DROP INDEX index_name ON table_name;

DB2/Oracle:

DROP INDEX index_name; 

**SQL AUTO INCREMENT Field**

An auto-increment Field is a numeric column that automatically generates a unique number, when a new record is inserted into a table.

The auto-increment field is typically the PRIMARY KEY field that we want to automatically be assigned a unique number,  every time a new record is inserted.

Syntax for MySQL

MySQL uses the AUTO_INCREMENT keyword to perform an auto-increment feature.

The following SQL defines the "Personid" column to be an auto-increment primary key field in the "Persons" table:

CREATE TABLE Persons (
 Personid int AUTO_INCREMENT PRIMARY KEY,
 LastName varchar(255) NOT NULL,
 FirstName varchar(255),
 Age int
);

The default starting value for AUTO_INCREMENT is 1, and it will increment by 1 for each new record.

To 


















