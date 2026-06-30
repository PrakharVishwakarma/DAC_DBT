# Database Technologies

### Q & A

### Import Databases

> mysql -u d0_12345_nilesh --system-command=ON -pNilesh@123

```SQL
USE classwork;

SELECT USER(), DATABASE();

SHOW TABLES;

SOURCE D:/Nilesh/Feb26/PG-AC/dbt/dbs/classwork-db.sql
-- is a client command
-- mysql cli reads commands from .sql file one-by-one and execute them on server

SHOW TABLES;

DESCRIBE books;

DESCRIBE emp;

DESCRIBE dept;
```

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
        - LONGTEXT - Max 2^32 chars - 4Gw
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
    - DATE (3-bytes) - 'yyyy-MM-dd'
        - '1000-01-01' to '9999-12-31'
    - TIME (3-bytes) - 'HHH:MM:SS' - Duration
        - +- 838 Hours
    - DATETIME (5-bytes) - 'yyyy-mm-dd HH:MM:SS'
        - '1000-01-01 00:00:00' to '9999-12-31 23:59:59'
    - TIMESTAMP (4-bytes) - 'yyyy-mm-dd HH:MM:SS' represented as integer
        - integer - represents seconds from epoch time '1970-01-01 00:00:00'
        - '1970-01-01 00:00:00' to '2038:...'
    - YEAR (1-byte) - 1901 to 2155
        - integer - years after 1901
* Misc Types
    - ENUM - Assigned from a fixed set of value
        ```SQL
        CREATE TABLE products(id INT, name VARCHAR(20), color ENUM('RED', 'GREEN', 'BLUE'));
        -- internally stored as int
        -- RED=1, GREEN=2, BLUE=3

        DESCRIBE products;

        INSERT INTO products VALUES (1, 'P1', 'RED');
        INSERT INTO products VALUES (2, 'P2', 'GREEN');
        INSERT INTO products VALUES (3, 'P3', 'BLUE');
        INSERT INTO products VALUES (5, 'P5', 'red');

        SELECT * FROM products;

        INSERT INTO products VALUES (4, 'P4', 'BLACK');

        SELECT *, color + 0 FROM products;
        ```
    - SET - Collection of values (fixed values).

        ```SQL
        CREATE TABLE files (name VARCHAR(20), perm SET('r', 'w', 'x'));
        -- set is internally stored as int
        -- r=1, w=2, x=4

        INSERT INTO files VALUES
        ('f1.txt', 'r'),
        ('f2.txt', 'r,w'),
        ('f3.txt', 'r,x'),
        ('f4.txt', 'r,w,x');

        SELECT * FROM files;

        INSERT INTO files VALUES
        ('f5.txt', 'd'); -- Error

        SELECT *, perm + 0 FROM files;
        ```

### SELECT query
* SELECT columns/exprs FROM tablename;
* SELECT * FROM tablename;
    * `*` -- all columns

#### Projection

```SQL
SELECT * FROM emp;

SELECT ename, sal, job, hire FROM emp;

SELECT ename AS `Employee Name`, sal AS Salary, hire `Hire Date` FROM emp;
-- Alias -- another name for column
-- Given using AS keyword. AS keyword is optional.
-- If Alias contains space or special char, put it in `back quotes`.
```

#### Computed Columns
* Expressions (Math or SQL fns) in SELECT.
* Expressions are calculated at runtime and results are shown to client.
* Results are only shown/projected (not stored in database).

```SQL
SELECT * FROM books;

-- display name, price and tax (5% of price).
SELECT name, price, price * 0.05 FROM books;

SELECT name, price, price * 0.05 AS tax FROM books;

SELECT name, price, price * 0.05 AS tax, price + price * 0.05 AS total FROM books;
```

#### DISTINCT
- Unique values (No duplicates)

```SQL
SELECT job FROM emp;

SELECT DISTINCT job FROM emp;
-- Unique job

SELECT deptno FROM emp;

SELECT DISTINCT deptno FROM emp;
-- Unique deptno

SELECT deptno,job FROM emp;

SELECT DISTINCT deptno, job FROM emp;
-- Unique combination of deptno and job

SELECT ename, DISTINCT deptno FROM emp;
-- Error: Cannot fetch individual columns with DISTINCT.
```

#### ORDER BY clause
* By default SELECT query gets the rows in any order (undefined).
* Use ORDER BY clause to arrange rows in sorted order -- by one or more columns.
* When SELECT ... ORDER BY query sent to server, the table data is fecthed in server memory, sorted there (using some sorting algorithm), and result sent back to client.
* Sorted result is not stored in server.
* ORDER BY is heavy operation (needs more time). Always do it on limited number of rows and columns (as required).

```SQL
SELECT * FROM emp ORDER BY ename;
-- ORDER BY ename --> ORDER BY ename ASC

SELECT * FROM emp ORDER BY sal DESC;

SELECT * FROM emp ORDER BY deptno;

SELECT * FROM emp ORDER BY deptno, job;
-- order1 - deptno, order2 - job

SELECT * FROM emp ORDER BY deptno, job, sal DESC;
-- order1 - deptno ASC, order2 - job ASc, order3 - sal DESC

SELECT * FROM emp ORDER BY deptno, job, sal DESC, ename;
-- order1 - deptno ASC, order2 - job ASc, order3 - sal DESC, order4 - ename ASC
```

```SQL
SELECT *, price * 0.05 AS tax FROM books
ORDER BY tax;
-- alias can be used in ORDER BY clause in MySQL
-- alias cannot be used in other alias (in same query) or WHERE clause in MySQL
```

#### LIMIT clause
* LIMIT clause -- limits number of rows to be sent to client.
    * LIMIT n -- first n rows
    * LIMIT m, n -- skip m rows and take next n rows

```SQL
SELECT * FROM emp LIMIT 3;
-- select 3 emps (any order) -- usually not useful

SELECT * FROM emp ORDER BY sal DESC LIMIT 1;
-- emp with highest sal

SELECT * FROM emp ORDER BY sal ASC LIMIT 1;
-- emp with lowest sal

SELECT * FROM emp ORDER BY sal ASC LIMIT 3;
-- 3 emps with lowest sal

SELECT * FROM emp ORDER BY sal DESC;
SELECT * FROM emp ORDER BY sal DESC LIMIT 3, 1;
-- emp with 4th highest sal
```

#### WHERE clause
* WHERE clause -- Criteria/Condition -- The records/rows to be processed.
* SELECT cols FROM table WHERE condition;
* Condition is given using
    - Relational/Comparison operators -- <, >, <=, >=, =, != or <>
    - Logical operators -->
        - AND --> cond1 AND cond2 AND cond3
        - OR --> cond1 OR cond2 OR cond3
        - NOT --> NOT cond
    - Misc operators
        - BETWEEN --> `col BETWEEN minval AND maxval`;
        - IN --> `col IN (val1, val2, ...)`
        - LIKE --> `col LIKE 'pattern'`
            - wildcard chars -- '%' -- any number of any chars
            - wildcard chars -- '_' -- any single char
        - IS NULL --> `col IS NULL`
            - NULL is speical value -- indicating no value present.
            - cannot be used with arithmetic and comparison operators -- unexpected results.
            - IS NULL -- check equality with NULL.
            - IS NOT NULL -- check inequality with NULL.

```SQL
SELECT * FROM emp;
-- all emp rows (no condition)

SELECT * FROM emp WHERE deptno = 30;
-- emps in dept 30

SELECT * FROM emp WHERE job != 'SALESMAN';
-- emps other than SALESMAN

SELECT * FROM emp WHERE sal < 1500;
-- emps with sal less than 1500.

SELECT * FROM emp WHERE sal > 2500;
-- emps with sal more than 2500.
```

```SQL
SELECT * FROM emp WHERE sal >= 1500 AND sal <= 2500;
-- emps in sal range 1500 to 2500 -- using AND 

SELECT * FROM emp WHERE sal BETWEEN 1500 AND 2500;
-- emps in sal range 1500 to 2500 -- using BETWEEN -- preferred

SELECT * FROM emp ORDER BY hire;

SELECT * FROM emp WHERE hire BETWEEN '1982-01-01' AND '1982-12-31';
-- emps hired in 1982

SELECT * FROM emp ORDER BY ename;

SELECT * FROM emp WHERE ename BETWEEN 'F' AND 'N';
SELECT * FROM emp WHERE ename != 'N' AND ename BETWEEN 'F' AND 'N';
-- emps whose name starts from 'F' to emps whose name starts from 'M'.

SELECT * FROM emp WHERE sal NOT BETWEEN 1000 AND 3000;
-- find all emps whose sal in not between 1000 and 3000.
```

```SQL
SELECT * FROM emp WHERE deptno = 10 OR job = 'ANALYST';
-- find emps in dept 10 or ANALYSTs

SELECT * FROM emp WHERE sal < 1000 OR sal > 3000;
-- find all emps whose sal in not between 1000 and 3000.

SELECT * FROM emp WHERE job = 'ANALYST' OR job = 'CLERK' OR job = 'MANAGER';
-- find all ANALYSTs, CLERKs, and MANAGERs.

SELECT * FROM emp WHERE job IN ('ANALYST', 'CLERK', 'MANAGER');
-- find all ANALYSTs, CLERKs, and MANAGERs.

SELECT * FROM emp WHERE deptno NOT IN (20, 30);
-- find all emps not working in dept 20 and 30.
```

```SQL
SELECT * FROM emp WHERE ename LIKE 'M%';
-- find all emps whose name start with 'M'

SELECT * FROM emp WHERE ename LIKE '%ER';
-- find all emps whose name ends with 'ER';

SELECT * FROM emp WHERE ename LIKE '%U%';
-- find all emps whose name contains 'U'

SELECT * FROM emp WHERE ename LIKE '%A%A%';
-- find all emps whose name contains 'A' multiple times.

SELECT * FROM emp WHERE ename NOT LIKE '%A%'; 
-- find all emps whose name doesn't contains A.

SELECT * FROM emp WHERE ename LIKE '%A%A%' AND ename NOT LIKE '%A%A%A%';
-- find all emps whose name contains 'A' twice.

SELECT * FROM emp WHERE ename LIKE '____';
-- find all emps whose name contains 4 letters.

SELECT * FROM emp WHERE ename BETWEEN 'T' AND 'Z' OR ename LIKE 'Z%';
-- find all emps whose name from T to Z.
```

```SQL
CREATE TABLE test2 (name VARCHAR(20));

INSERT INTO test2 VALUES ('JOHN'), ('JANE'), ('_BILL'), ('%STEVE');

SELECT * FROM test2 WHERE name LIKE '\%%';
-- find names starting with '%'.

SELECT * FROM test2 WHERE name LIKE '\_%';
-- find names starting with '_'.
```

```SQL
SELECT * FROM emp WHERE comm IS NOT NULL;
-- find emps who gets commission.

SELECT * FROM emp WHERE comm IS NULL;
-- find emps not getting commission

SELECT *, sal + comm FROM emp;
-- cannot use NULL with arithmetic operators too.
-- handled using special SQL functions.
```

* String comparison in MySQL is by default case insensitive.
    * This is more user friendly.
    * However, may not be suitable in few cases e.g. passwd comparison.
        - For this you can convert string to bytes (binary) and then compare.

```SQL
SELECT * FROM books;

SELECT * FROM books WHERE name = 'C++ Primer'; -- case-insensitive compare
-- book is selected

SELECT * FROM books WHERE name = 'C++ PRIMER'; -- case-insensitive compare
-- book is selected

SELECT name, BINARY(name) FROM books;

SELECT * FROM books WHERE BINARY(name) = BINARY('C++ Primer'); -- case-sensitive compare
-- book is selected

SELECT * FROM books WHERE BINARY(name) = BINARY('C++ PRIMER'); -- case-sensitive compare
-- book is not selected
```

#### SELECT Syntax

```SQL
SELECT columns/expressions FROM tablename
WHERE condition
ORDER BY column(s)
LIMIT m, n;
```

```SQL
-- display name, sal of emp with highest sal in dept 30.
SELECT ename, sal FROM emp
WHERE deptno = 30
ORDER BY sal DESC
LIMIT 1;
```

#### SELECT clause execution order
* SELECT ... FROM ... WHERE ... ORDER BY ... LIMIT ...;
    * 1. FROM ....
    * 2. WHERE ...
    * 3. Projection ...
    * 4. ORDER BY ...
    * 5. LIMIT ...

### UPDATE query
* To update records in database. Changes are stored in server disk.
    * Can modify one or more columns from one or more rows.
* UPDATE tablename SET col1=newvalue1, col2=newvalue2, ... WHERE condition;
    * If WHERE clause is missing, it will update all the rows.

```SQL
SELECT * FROM books;

UPDATE books SET price=200.0 WHERE id=1001;
-- change price of book 1001 to 200.0.

SELECT * FROM books;

UPDATE books SET price=price + price * 0.10 WHERE subject = 'Java Programming';
-- increase price of all books of Java Programming by 10%.

SELECT * FROM books;

-- increase id of all books of C++ Programming by 20 and decrease price by 100.
UPDATE books SET id = id + 20, price = price - 100 WHERE subject = 'C++ Programming';

SELECT * FROM books;

UPDATE books SET price = price * 1.05;
-- increase price of all books by 5%.

SELECT * FROM books;
```

### DELETE query
* Delete one/more rows (not columns).
* DELETE FROM tablename WHERE condition;
    * If WHERE clause is missing, all records are deleted.

```SQL
DELETE FROM books WHERE price < 200.0; 
-- delete all books with price less than 200.

SELECT * FROM books;

DELETE FROM books WHERE subject = 'C++ Programming';
-- delete all books of 'C++ Programming'.

DELETE FROM books;
-- delete all books. but retain books table structure.

DESCRIBE books;
```

### DQL vs DML
* DQL -- SELECT
* DML -- INSERT, UPDATE, DELETE
* DQL -- Only query the data -- no changes in db.
* DML -- Data manipulation -- changes saved in db.

### TRUNCATE query
* Delete all rows from the table. But retains table structure.
* TRUNCATE TABLE tablename;
* DDL Query

```SQL
SELECT * FROM salgrade;

TRUNCATE TABLE salgrade;

SELECT * FROM salgrade;

DESCRIBE salgrade;
```

### DROP query
* Drop whole table/database.
* DROP TABLE tablename;
    - Delete table data and table structure.
* DROP DATABASE dbnname;
    - Delete whole database (with all tables in it).
* DDL command

```SQL
SHOW TABLES;

DROP TABLE test2;
-- drops test2 table

SHOW TABLES;

DROP TABLE salgrade;
-- drops salgrade table

SHOW TABLES;
```

```SQL
SHOW GRANTS;

SHOW DATABASES;

DROP DATABASE classwork;

SHOW DATABASES;

SHOW GRANTS;
```

### DELETE vs TRUNCATE vs DROP TABLE
* DELETE
    - DML operation
    - Can be rollbacked (undone)
    - Delete one/more rows based on given condition
    - Table structure is intact (not modified/deleted)
    - Slower

* TRUNCATE
    - DDL operation
    - Cannot be rollbacked (undone)
    - Delete all the rows in table
    - Table structure is intact (not modified/deleted)
    - Faster than DELETE

* DROP TABLE
    - DDL operation
    - Cannot be rollbacked (undone)
    - Delete all the rows in the table as well as deletes table structure.
    - Faster than TRUNCATE
