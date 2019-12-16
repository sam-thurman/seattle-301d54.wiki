# SQL
* SQL- structured query language
* language designed to allow both technical and non-technical users  to query, manipulate, and transform data from a relational database
* SQL databases provide safe and scalable storage for millions of websites and mobile applications
* A _relational database_ represents a collection of related (two-dimensional) tables
* each SQL table is formatted pretty much like an Excel Spreadsheet (fixed number of named columns (the attributes or properties of the table) and any number of rows of data)
## TABLE MANIPULATION
* `CREATE TABLE "table_name"` Create a table in a database (CREATE TABLE Person)
### data types
* integer(size)/int(size)/tinyint(size)- Hold integers only. The maximum number of digits are specified in parenthesis
* decimal(size, d)/numeric(size,d)- Hold numbers with fractions. The maximum number of digits are specified in "size". The maximum number of digits to the right of the decimal is specified in "d"
* char(size)- Holds a fixed length string (can contain letters, numbers, and special characters). The fixed size is specified in parenthesis
* varchar(size)- Holds a variable length string (can contain letters, numbers, and special characters). The maximum size is specified in parenthesis
* date(yyyymmdd)- Holds a date
* `ALTER TABLE table_name ADD column_name datatype`  Add columns in an existing table (ALTER TABLE Person ADD Sex char(6))
* `ALTER TABLE table_name DROP column_name datatype` Delete columns in an existing table (ALTER TABLE Person DROP Sex char(6))
* `DROP TABLE table_name` Delete a table (DROP TABLE Person)
## INDEX MANIPULATION
* `CREATE INDEX index_name ON table_name (column_name_1, column_name_2, ...)` Create a simple index (CREATE INDEX PersonIndex ON Person (LastName, FirstName))
* `CREATE UNIQUE INDEX index_name ON table_name (column_name_1, column_name_2, ...)` Create a unique index (CREATE UNIQUE INDEX PersonIndex ON Person (LastName DESC))
* `DROP INDEX table_name.index_name` Delete a index (DROP INDEX Person.PersonIndex)

[MORE CHEATSHEET ON SQL](http://www.cheat-sheets.org/sites/sql.su/)