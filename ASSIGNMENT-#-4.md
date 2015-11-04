
## What does Data Definition Language (DDL) mean?
A data definition language (DDL) is a computer language used to create and modify the structure of database objects in a database. These database objects include views, schemas, tables, indexes, etc. 

This term is also known as data description language in some contexts, as it describes the fields and records in a database table.


•	CREATE: This command builds a new table and has a predefined syntax.

•	ALTER: An alter command modifies an existing database table. 

•	DROP: A drop command deletes a table, index or view.
 
## What is Data Manipulation Language?

A data manipulation language (DML) is a family of syntax elements similar to a computer Programming language  used for selecting, inserting, deleting and updating data in a dataase. Performing read-only queries of data is sometimes also considered a component of DML.
A popular data manipulation language is that of Structured Query Language (SQL), which is used to retrieve and manipulate data in a relational database.[ Other forms of DML are those used by IMS/DLI, CODASYL databases, such as IDMS and others.
Data manipulation language comprises the SQL data change statements, which modify stored data but not the schema or database objects. Manipulation of persistent database objects, e.g., tables or stored procedures, via the SQL schema statements, rather than the data stored within them, is considered to be part of a separate data definition language. In SQL these two categories are similar in their detailed syntax, data types, expressions etc., but distinct in their overall function. 


## Wath are the difference between DDL and DML?


**DDL**

Data Definition Language (DDL) statements are used to define the database structure or schema. Some examples:
o	CREATE - to create objects in the database
o	ALTER - alters the structure of the database
o	DROP - delete objects from the database
o	TRUNCATE - remove all records from a table, including all spaces allocated for the records are removed
o	COMMENT - add comments to the data dictionary
o	RENAME - rename an object
**DML**	

Data Manipulation Language (DML) statements are used for managing data within schema objects. Some examples:
o	SELECT - retrieve data from the a database
o	INSERT - insert data into a table
o	UPDATE - updates existing data within a table
o	DELETE - deletes all records from a table, the space for the records remain
o	MERGE - UPSERT operation (insert or update)
o	CALL - call a PL/SQL or Java subprogram
o	EXPLAIN PLAN - explain access path to data
o	LOCK TABLE - control concurrency

# SQL General Data Types


Each column in a database table is required to have a name and a data type.
SQL developers have to decide what types of data will be stored inside each and every table column when creating a SQL table. The data type is a label and a guideline for SQL to understand what type of data is expected inside of each column, and it also identifies how SQL will interact with the stored data.
The following table lists the general data types in SQL:


**Data type	Description**

CHARACTER(n)	Character string. Fixed-length n


VARCHAR(n) or CHARACTER VARYING(n)	        Character string. Variable length. Maximum length n.


BINARY(n)	Binary string. Fixed-length n.


BOOLEAN	Stores TRUE or FALSE values.




BINARY VARYING(n)	Binary string. Variable length. Maximum length n.


INTEGER(p)	Integer numerical (no decimal). Precision p.


SMALLINT	Integer numerical (no decimal). Precision 5.


INTEGER	Integer numerical (no decimal). Precision 10.


BIGINT	Integer numerical (no decimal). Precision 19.


DECIMAL(p,s)	Exact numerical, precision p, scale s. Example: decimal(5,2) is a number that has 3 digits before the decimal and 2 digits after the decimal.


NUMERIC(p,s)	Exact numerical, precision p, scale s. (Same as DECIMAL).


FLOAT(p)	Approximate numerical, mantissa precision p. A floating number in base 10 exponential notation. The size argument for this type consists of a single number specifying the minimum precision.


REAL	Approximate numerical, mantissa precision 7.


FLOAT	Approximate numerical, mantissa precision 16.


DOUBLE PRECISION	Approximate numerical, mantissa precision 16.


DATE	Stores year, month, and day values.


TIME	Stores hour, minute, and second values.


TIMESTAMP	Stores year, month, day, hour, minute, and second values.


INTERVAL	Composed of a number of integer fields, representing a period of time, depending on the type of interval.


ARRAY	A set-length and ordered collection of elements.


MULTISET	A variable-length and unordered collection of elements.


XML	Stores XML


# Difference between Char and VarchaR:

**CHAR**

1.	Used to store character string value of fixed length.
2.	The maximum no. of characters the data type can hold is 255 characters.
3.	It's 50% faster than VARCHAR.
4.	Uses static memory allocation.


**VARCHAR**

1.	Used to store variable length alphanumeric data.
2.	The maximum this data type can hold is up to Pre-MySQL 5.0.3 :: 255 characters. In MySQL 5.0.3+ :: 65,535 characters shared for the row.
3.	It's slower than CHAR.
4.	Uses dynamic memory allocation





