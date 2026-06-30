# Database Technologies

### Syllabus
* RDBMS - MySQL
    * SQL - Data operations
    * PSM - Stored Procedure, Function, Triggers
    * Architecture, Data types, Transactions & Locking
* NoSQL Introduction - Mongo
    * NoSQL concepts
    * Basic Data operations

### Evaluation - 100 Marks
* 40 Marks - CMCE - MCQ based
* 40 Marks - Lab Exam
* 20 Marks - Internal
    * 10 Marks - Self Learning (Leetcode problems, ...)
    * 10 Marks - Surprise Quiz or Lab assignments

### DBMS
* Before DBMS - Programs storing/managing data into files.
* DBMS - Database Management System - Data managment - CRUD ops
    - C - Create (Add new records)
    - R - Retrieve (Get records, Find records)
    - U - Update (Modify records)
    - D - Delete (Delete records)
* DBMS Types
    - Traditional Databases - e.g. Excel, Foxpro, DBstar, ...
    - Relational Databases - e.g. Oracle, MySQL, MS-SQL, PostgreSQL, ..
    - NoSQL Databases - e.g. Mongo, Cassandra, DynamoDb, Neo4J, ...

### Traditional Database
- File based
- Less secure
- Single user (Only process can open/modify it)
- File locking
- Non-distributed (Single machine)
- Limited amount of data (MBs)
- Data relations need to manage programmatically
- More coding (in applications)

### Relational DBMS
- 1970 - E.F.Codd (Mathematician) - Data model based Set theory.
- Relation
    ```
    X = {1, 2, 3}
    Y = {2, 4, 6}
    R => Y = 2X
    ```
- Students & Courses data
    ```
    course_ids = { 10, 20 }
    course_names = { AC, MC }
    ```
    ```
    rolls = { 1, 2, 3 }
    names = { S1, S2, S3 }
    marks = { 80, 90, 70 }
    courses = { 10, 20, 10 }
    ```
- Tabular data - Fixed structure (fixed columns)
- More secure
- Server-Client architecture - Data processing at server
- Multi-user
- Manage huge data (100s of GB to TBs)
- Built-in relation management (Joins)
- Table locking and/or row locking
- Examples:
    - Modern Production Db: Oracle, MySQL, MS-SQL, PostgreSQL, ..
    - Single-user RDBMS: Derby, SQLite, MS-Access, ...
- Common programming language: SQL

### SQL - Structured Query Language
- Original Name: RQBE - Relational Query By Example
- ANSI Standardized - SQL - 1987 - 1st Standardization
- SQL is case insensitive.
    - On UNIX (Linux, Mac, ...) - database names and table names are case sensitive.
- My Conventions - Keywords in capital, Names in small case.
- Table/Column Names - Alpha-numeric, Special symbols: _, #, $.
    - If name contains #, $ and special chars then it must be in back quotes.
    - Max 30 chars (as per standard).
- Five categories:
    - DDL - Data Definition Language - Table structure
        - CREATE DATABASE, CREATE TABLE, ALTER TABLE, DROP TABLE, ...
    - DML - Data Manipulation Language - Table data (Write)
        - INSERT, UPDATE, DELETE
    - DQL - Data Query Language - Table data (Read)
        - SELECT (filtering, sorting, limit, grouping, joins, subqueries, ...)
    - DCL - Data Control Language - Security
        - GRANT, REVOKE, CREATE USER, ...
    - TCL - Transaction Control Language - Transactions
        - START TRANSACTION, COMMIT, ROLLBACK, ...

### MySQL
- MySQL in a RDBMS (Program) - 1995 - Michael W.
- Named after his daugther - Myia.
- MySQL (1995) --> Sun Microsystem (2008) --> Oracle (2010)
- Open-source & Free RDBMS (Community Edition)
- Enterprise Edition - Some extra features.
- MySQL can work with multiple SQL engines and storage.
    - MYISAM (MySQL < 5.5)
    - InnoDb (MySQL 5.5+)
    - NDB
- MySQL installation
    - See screenshots

### MySQL queries
- Run mysql CLI client (mysql.exe) from terminal/command prompt.
```sh
terminal> mysql -u root -p
Password: ******
```
- OR
```sh
terminal> mysql -u root -ppasswd
```
- OR (to enable OS commands like "cls" for MySQL 9.x)
```sh
terminal> mysql -u root --system-command=ON -ppasswd
```
- SQL queries
```SQL
SELECT VERSION();

SELECT USER();

SELECT DATABASE(); -- default NULL
```

```SQL
SHOW DATABASES;

CREATE DATABASE classwork;

SHOW DATABASES;

USE classwork;

SELECT DATABASE();
```
* Good practice -- Not to user "root" (admin) login for data operations.
    * Use it only for -- creating user, creating database, giving permissions, ...
```SQL
CREATE USER 'd0_12345_nilesh'@'localhost' IDENTIFIED BY 'Nilesh@123';

-- mysql -u d1_96378_PRAKHAR -p

GRANT ALL ON classwork.* TO 'd0_12345_nilesh'@'localhost';

EXIT;
```

* Login with created user...
```sh
terminal> mysql -u d0_12345_nilesh --system-command=ON -pNilesh@123
```

```SQL
SHOW DATABASES;

USE classwork;

SELECT USER(), DATABASE();

SHOW TABLES;

CREATE TABLE courses(id INT, name CHAR(20));

SHOW TABLES;

DESCRIBE courses;

INSERT INTO courses VALUES (1, 'AC');
INSERT INTO courses VALUES (2, 'MC');
INSERT INTO courses VALUES
(3, 'ESD'), (4, 'BDA'), (5, 'ITISS');

SELECT * FROM courses;

CREATE TABLE students (roll INT, name VARCHAR(20), marks DOUBLE, course_id INT);

SHOW TABLES;

DESCRIBE students;

INSERT INTO students VALUES (1, 'S1', 80.0, 1);

INSERT INTO students(roll, name, marks, course_id) VALUES (2, 'S2', 90.0, 2);

INSERT INTO students(roll, name, course_id, marks) VALUES (3, 'S3', 1, 70.0);

INSERT INTO students(roll, name, course_id) VALUES (4, 'S4', 3), (5, 'S5', 3);

SELECT * FROM students;
```

### Data Models
* Conceptual model
    * Entities & their relations.
    * student entity
    * course entity
    * 'student' enrolled in 'course'.
* Logical model - table structure
    * courses table
        * id, name
    * students table
        * roll, name, marks, course_id
    * students.course_id --> course.id
* Physical model - table structure with types.
    * courses table
        * id (INT), name (CHAR(20))
    * students table
        * roll (INT), name (VARCHAR(20)), marks (DOUBLE), course_id (INT)

### Data layout
* Logical layout (Codd's rules)
    * Data divided into tables.
    * Tables = Rows + Columns.
    * Tables related to each other.
* Physical layout (DB implementation)
    * Where and How data is stored?
    * Depends on DB software.

### MySQL Data types
* Numeric Types (Integers)
    - TINYINT -- 1 byte -- +-2^7
    - SMALLINT -- 2 bytes -- +-2^15
    - MEDIUMINT -- 3 bytes -- +-2^23
    - INT -- 4 bytes -- +-2^31
    - BIGINT -- 8 bytes -- +-2^63
    - BIT(n) -- n bits
* Numeric Types (Floating Point)
    - FLOAT -- 4 bytes -- single precision
    - DOUBLE -- 8 bytes -- double precision
    - DECIMAL(m,n) -- total m digits with n digits after decimal point
        - e.g. DECIMAL(8,2) --> 2 places after decimal & max 6 places before decimal.
            - 123.4 --> 000123.40
        - exact precision
* String Types
    - CHAR(n) - Fixed length - Max 255 chars
    - VARCHAR(n) - Variable length - Max 65535 chars
    - TEXT(n) - External char variable length
        - TINYTEXT - Max 2^8 chars - 256
        - TEXT - Max 2^16 chars - 64K
        - MEDIUMTEXT - Max 2^24 chars
        - LONGTEXT - Max 2^32 chars - 4G

```SQL
CREATE TABLE test1(c1 CHAR(10), c2 VARCHAR(10), c3 TEXT(10));
DESCRIBE test1;
INSERT INTO test1 VALUES('ABC', 'PQR', 'XYZ'); -- Okay
INSERT INTO test1 VALUES('DEGG', 'STUV', 'WXYZ'); -- Okay
INSERT INTO test1 VALUES('ABCDEFGHIJK', 'PQR', 'XYZ'); -- Error: c1 column length
INSERT INTO test1 VALUES('ABC', 'PQRSTUVWXYZ', 'XYZ'); -- Error: c2 column length
INSERT INTO test1 VALUES('ABC', 'PQR', 'XYZABCDEFGHIJK'); -- Okay

SELECT * FROM test1;
```

* Binary Types
    - BINARY(n) - Fixed length - Max 255 bytes
    - VARBINARY(n) - Variable length - Max 65535 bytes
    - BLOB(n) - External binary variable length
        - TINYBLOB - Max 2^8 bytes - 256
        - BLOB - Max 2^16 bytes - 64K
        - MEDIUMBLOB - Max 2^24 bytes
        - LONGBLOB - Max 2^32 bytes - 4G
        - Storage similar to TEXT (external).
        - Advice: Do not use BLOBs. Slow down database.

* Date/Time Types
* Misc Types


CREATE TABLE employees (
    emp_id INT PRIMARY KEY AUTO_INCREMENT,   -- Integer, auto-incremented ID
    first_name VARCHAR(50),                  -- String (variable length)
    last_name VARCHAR(50),                   -- String
    email VARCHAR(100) UNIQUE,               -- String, unique constraint
    hire_date DATE,                          -- Date type
    salary DECIMAL(10,2),                    -- Decimal for money values
    is_active BOOLEAN                        -- Boolean flag
);

INSERT INTO employees (first_name, last_name, email, hire_date, salary, is_active)
VALUES
    ('Alice', 'Johnson', 'alice.johnson@example.com', '2023-01-15', 55000.00, TRUE),
    ('Bob', 'Smith', 'bob.smith@example.com', '2022-11-01', 62000.00, TRUE),
    ('Charlie', 'Brown', 'charlie.brown@example.com', '2021-07-20', 48000.00, FALSE),
    ('Diana', 'Prince', 'diana.prince@example.com', '2024-03-10', 75000.00, TRUE),
    ('Ethan', 'Hunt', 'ethan.hunt@example.com', '2020-09-05', 68000.00, TRUE);