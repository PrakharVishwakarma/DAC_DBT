# Database Technologies

### Q & A
* Sales Database queries
    ```SQL
    USE sales;

    -- display cust name and sp name for each order
    SELECT o.onum, c.cname, s.sname FROM orders o
    INNER JOIN customers c ON o.cnum = c.cnum
    INNER JOIN salespeople s ON o.snum = s.snum;

    -- salespeople living in same city
    SELECT s1.sname, s2.sname, s1.city FROM salespeople s1
    INNER JOIN salespeople s2 ON s1.city = s2.city
    WHERE s1.snum < s2.snum;
    ```

* Table Aliases
    - If we are accessing columns with different names (in two tables), no need to use aliases or table names with them.
    - If we are accessing columns with same name (from two tables), we need to resolve the ambiguity using table name or aliases.
    - Good practice: Always create aliases and access columns (same or different names) using aliases to make query more readable.

    ```SQL
    USE classwork;
    
    -- inner join on tbl1 & tbl2
    SELECT c1, c2 FROM tbl1
    INNER JOIN tbl2 ON c1 = c2;

    -- display dept name and emp name
    SELECT dname, ename FROM emp
    INNER JOIN dept ON emp.deptno = dept.deptno;

    -- display dept name and emp name -- more readable
    SELECT d.dname, e.ename FROM emp e
    INNER JOIN dept d ON e.deptno = d.deptno;
    ```

* Legacy Join Syntax
    * FROM clause lists all tables to be joined and use appropriate WHERE clause to filter the records as per requirement.

    ```SQL
    -- display dept name and emp name
    SELECT e.ename, d.dname FROM emp e, dept d WHERE e.deptno = d.deptno;
    ```

### Set Operators
* Combine output of two SELECT queries. Not for setting relations in columns.
* Both query outputs must have same number of columns.

    ```SQL
    CREATE TABLE t1 (c1 CHAR(1));
    CREATE TABLE t2 (c2 CHAR(1));
    INSERT INTO t1 VALUES ('A'), ('B'), ('C'), ('D');
    INSERT INTO t2 VALUES ('B'), ('C'), ('X'), ('Y');
    ```
    ```SQL
    SELECT * FROM t1;
    SELECT * FROM t2;
    ```
* UNION ALL -- append output of second query to the output of first query.
    - values may duplicate.

    ```SQL
    (SELECT * FROM t1)
    UNION ALL
    (SELECT * FROM t2);
    -- A, B, C, D, B, C, X, Y
    ```
* UNION -- append output of second query to the output of first query.
    - remove duplicate values.

    ```SQL
    (SELECT * FROM t1)
    UNION
    (SELECT * FROM t2);
    -- A, B, C, D, X, Y
    ```

* INTERSECT -- common rows from output of two queries.
    ```SQL
    (SELECT * FROM t1)
    INTERSECT
    (SELECT * FROM t2);
    -- B, C
    ```

* EXCEPT -- rows from output of first query except the rows from output of second query.
    - set1 - set2 (remove elements from set1 which are present in set2).
    ```SQL
    (SELECT * FROM t1)
    EXCEPT
    (SELECT * FROM t2);
    -- A, D
    ```
* Problems
    ```SQL
    -- display deptwise total sal. (subtotal)
    SELECT deptno, SUM(sal) total FROM emp GROUP BY deptno;

    -- display total sal of all emps. (grand total)
    SELECT SUM(sal) FROM emp;
    
    -- display deptwise total sal along with grand total sal.
    (SELECT deptno, SUM(sal) total FROM emp GROUP BY deptno)
    UNION
    (SELECT SUM(sal) FROM emp);
    -- error: columns must be same

    (SELECT deptno, SUM(sal) total FROM emp GROUP BY deptno)
    UNION
    (SELECT NULL, SUM(sal) FROM emp);

    (SELECT deptno, SUM(sal) total FROM emp GROUP BY deptno)
    UNION
    (SELECT 'Grand Total', SUM(sal) FROM emp);
    ```

    ```SQL
    -- display emp with highest sal and lowest sal.
    (SELECT * FROM emp ORDER BY sal DESC LIMIT 1)
    UNION
    (SELECT * FROM emp ORDER BY sal ASC LIMIT 1);
    ```

    ```SQL
    -- Full Outer Join
    USE joins;
    
    SELECT e.ename, d.dname FROM emps e
    LEFT JOIN depts d ON e.deptno = d.deptno;

    SELECT e.ename, d.dname FROM emps e
    RIGHT JOIN depts d ON e.deptno = d.deptno;

    SELECT e.ename, d.dname FROM emps e
    FULL OUTER JOIN depts d ON e.deptno = d.deptno;
    -- Not supported in MySQL.

    (SELECT e.ename, d.dname FROM emps e
    LEFT JOIN depts d ON e.deptno = d.deptno)
    UNION
    (SELECT e.ename, d.dname FROM emps e
    RIGHT JOIN depts d ON e.deptno = d.deptno);
    ```

### Constraints
* Table columns can be given constraints. Ensures data validity / data integrity.
* Minimize data entry mistakes (by giving errors).
* On each DML, the values are checked against the constraints (rules).
    * More constraints --> Slower DML.
* Constraints
    * NOT NULL - NULL value is not allowed in that column.
    * UNIQUE - Duplicate value is not allowed in that column.
    * CHECK - Values in the column must satisfy the given condition.
    * PRIMARY KEY - Column value must be unique and cannot be NULL.
    * FOREIGN KEY - Column value must match with parent tables PRIMARY KEY.
* Constraints can be applied (while CREATE TABLE)
    * Column Level -- written beside the column
        - NOT NULL is always at Column level.
    * Table Level -- written after all the columns
        - Must if a constraint is on multiple column.
* Examples
    ```SQL
    USE classwork;

    CREATE TABLE products(
                id INT NOT NULL UNIQUE, 
                name VARCHAR(20) NOT NULL UNIQUE,
                description VARCHAR(100), 
                price DOUBLE NOT NULL CHECK (price >= 1.0)
            );
    DESCRIBE products;
    
    INSERT INTO products VALUES(1, 'P1', 'Desc1', 100.0);
    INSERT INTO products(id, name, price) VALUES(2, 'P2', 200.0);
    SELECT * FROM products;

    INSERT INTO products(id, name) VALUES(3, 'P3'); -- Error: price cannot be NULL
    INSERT INTO products(id, name, price) VALUES(3, 'P3', 0.0); -- Error: CHECK constraint violated -- price must be > 1.0
    INSERT INTO products(id, name, price) VALUES(4, 'P2', 300.0); -- Error: Name must be unique.

    DROP TABLE products;
    ```

    ```SQL
    CREATE TABLE products(
                id INT NOT NULL, 
                name VARCHAR(20) NOT NULL,
                description VARCHAR(100), 
                price DOUBLE NOT NULL,
                tax DOUBLE NOT NULL,
                -- table level constraints after all column defns in CREATE TABLE
                UNIQUE(id),
                UNIQUE(name),
                CHECK(price + tax >= 1.0)
            );
    DESCRIBE products;

    INSERT INTO products VALUES (1, 'P1', NULL, 0.8, 0.3); -- okay

    INSERT INTO products VALUES (1, 'P1', NULL, 0.8, 0.1); -- error
    ```

    ```SQL
    -- students table -- std, roll, name, marks. roll num in each std begin from 1.
    -- roll num should not be repeated in same std.
    CREATE TABLE students (
        std INT,
        roll INT,
        name VARCHAR(20),
        marks DOUBLE,
        UNIQUE(std, roll),
        CHECK(roll >= 1)
    );
    DESCRIBE students;

    INSERT INTO students VALUES(1, 1, 'Soham', 76);
    INSERT INTO students VALUES(1, 2, 'Sakshi', 86);
    INSERT INTO students VALUES(1, 3, 'Prisha', 97);
    INSERT INTO students VALUES(2, 1, 'Madhura', 96);
    INSERT INTO students VALUES(1, 2, 'Sarthak', 86); -- error
    INSERT INTO students VALUES(NULL, NULL, 'Sagar', 76); -- okay
    INSERT INTO students VALUES(NULL, NULL, 'Shreya', 96); -- okay (nulls not compared)
    ```

#### Primary Key
* PK is unique identity of each record. It must be unique and cannot be NULL.
* One table may have one/more unique keys (constraints); but it must have a "single" primary key.
* Natural PK: Given the data choose the unique possible field.
    * people: first name, last name, email, passwd, mobile, address.
        * Possible PKs -- email or mobile (candidate keys)
        * Programmer may choose one -- e.g. email -- Primary Key.
    * syntax:
        ```SQL
        CREATE TABLE people(fname VARCHAR(20), lname VARCHAR(20), email VARCHAR(20) PRIMARY KEY, paswd VARCHAR(20), mobile CHAR(12), addr VARCHAR(100));
        ```
        ```SQL
        CREATE TABLE people(fname VARCHAR(20), lname VARCHAR(20), email VARCHAR(20), paswd VARCHAR(20), mobile CHAR(12), addr VARCHAR(100), PRIMARY KEY (email));
        ```
* Composite PK:
    * students: std, roll, name, marks. - roll nums may duplicate across the stds but not in same std.
        ```SQL
        DROP TABLE IF EXISTS students;

        CREATE TABLE students(std INT, roll INT, name VARCHAR(20), marks DOUBLE, PRIMARY KEY (std, roll));

        DESCRIBE students;
        ```
* Surrogate PK: Most common
    * voters: name, address, age, voter_id (SPK)
    * restaurant_bills: table, customer name, amount, bill_id (SPK) 
    * Example 1:
        ```SQL
        DROP TABLE IF EXISTS products;
        CREATE TABLE products(id INT PRIMARY KEY, name VARCHAR(20), price DOUBLE);

        INSERT INTO products VALUES (1, 'P1', 100);
        INSERT INTO products VALUES (2, 'P2', 200);
        INSERT INTO products VALUES (3, 'P3', 100);
        SELECT * FROM products;
        ```
    * Usually these Surrogate PKs are auto-generated. Auto-generation feature may differ from db to db e.g. MySQL AUTO_INCREMENT, SQL Server IDENTITY, Oracle SEQUENCE, ...
        ```SQL
        CREATE TABLE voters (id INT PRIMARY KEY AUTO_INCREMENT, name VARCHAR(40), age INT);
        INSERT INTO voters VALUES (default, 'P1', 54);
        INSERT INTO voters VALUES (default, 'P2', 57);
        INSERT INTO voters (name, age) VALUES ('P3', 23);
        INSERT INTO voters (name, age) VALUES ('P4', 45);
        SELECT * FROM voters;

        INSERT INTO voters VALUES (3, 'P5', 54); -- error -- duplicate PK
        INSERT INTO voters VALUES (5, 'P5', 54); -- okay (but not common)

        INSERT INTO voters VALUES (9, 'P9', 44);
        INSERT INTO voters (name, age) VALUES ('P10', 45); -- ??
        SELECT * FROM voters;

        DELETE FROM voters WHERE id IN (1, 2);
        SELECT * FROM voters;

        INSERT INTO voters (name, age) VALUES ('P11', 42);
        SELECT * FROM voters;
        SELECT LAST_INSERT_ID(); -- returns id (pk) of last inserted record.
        
        ALTER TABLE voters AUTO_INCREMENT=100; -- to reset auto-incr value

        INSERT INTO voters (name, age) VALUES ('P13', 41); -- new rec with id 100
        SELECT * FROM voters;
        ```

#### Foreign Key
* Represents relation to other table. It is usually mapped to PK of related table.
    * dept table: deptno, dname, loc -- PK = deptno (parent table)
    * emp table: empno, ename, job, sal, deptid -- FK = deptid (mapped to deptno PK) (child table)
* FK of child table is mapped to PK of parent table. If that PK is not available, the INSERT or UPDATE operations on child table for those absent keys will fail. Also, you cannot delete the parent row (from parent table), if corresponding child rows are present. This ensures data integrity.
* FK column may have duplicate values or NULL values.
* Example:
    ```SQL
    DROP TABLE IF EXISTS courses;
    DROP TABLE IF EXISTS students;

    CREATE TABLE courses (id INT PRIMARY KEY, name VARCHAR(20));
    CREATE TABLE students (roll INT PRIMARY KEY, name VARCHAR(20), marks DOUBLE, course_id INT REFERENCES courses(id));

    DESCRIBE courses;
    DESCRIBE students;

    INSERT INTO courses VALUES (1, 'AC'), (2, 'MC');
    INSERT INTO courses VALUES (3, 'AI');

    INSERT INTO students VALUES (1, 'S1', NULL, 1);
    INSERT INTO students VALUES (2, 'S2', NULL, 2);
    INSERT INTO students VALUES (3, 'S3', NULL, 1);
    INSERT INTO students VALUES (4, 'S4', NULL, 1);
    INSERT INTO students VALUES (5, 'S5', NULL, 2);

    INSERT INTO students VALUES (6, 'S6', NULL, 4); -- error
    DELETE FROM courses WHERE id=2; -- error

    UPDATE students SET course_id=4 WHERE roll=2; -- error
    UPDATE courses SET course_id=5 WHERE id=1; -- error
    
    DELETE FROM courses WHERE id=3; -- okay (no child rows present)
    ```
    ```SQL
    ALTER TABLE emp ADD PRIMARY KEY (empno);

    ALTER TABLE dept ADD PRIMARY KEY (deptno);

    ALTER TABLE emp ADD FOREIGN KEY (deptno) REFERENCES dept(deptno);

    INSERT INTO emp(empno, deptno, sal) VALUES (1, 50, 2000.0); -- error
    INSERT INTO emp(empno, deptno, sal) VALUES (2, NULL, 500.0); -- okay
    ```

    ```SQL
    DROP TABLE IF EXISTS depts;
    DROP TABLE IF EXISTS emps;
    
    CREATE TABLE depts (deptno INT, 
                    dname VARCHAR(20),
                    PRIMARY KEY (deptno)
                );
    INSERT INTO depts VALUES (10, 'DEV');
    INSERT INTO depts VALUES (20, 'QA');
    INSERT INTO depts VALUES (30, 'OPS');
    INSERT INTO depts VALUES (40, 'ACC');

    CREATE TABLE emps (empno INT, 
                    ename VARCHAR(20), 
                    deptno INT, 
                    mgr INT,
                    PRIMARY KEY (empno),
                    FOREIGN KEY (deptno) REFERENCES depts (deptno) 
                    ON DELETE CASCADE ON UPDATE CASCADE
                );
    INSERT INTO emps VALUES (1, 'Amit', 10, 4);
    INSERT INTO emps VALUES (2, 'Rahul', 10, 3);
    INSERT INTO emps VALUES (3, 'Nilesh', 20, 4);
    INSERT INTO emps VALUES (4, 'Nitin', 50, 5); -- error
    
    DELETE FROM depts WHERE deptno=40; -- okay (no emps in dept 40)
    DELETE FROM depts WHERE deptno=20; -- ON DELETE CASCADE -- delete corresponding child rows and then delete the parent row. 

    SELECT * FROM depts;
    SELECT * FROM emps;

    UPDATE depts SET deptno = 60 WHERE deptno = 10; -- ON UPDATE CASCADE -- update fk in corresponding child rows and then update pk in depts.
    
    SELECT * FROM depts;
    SELECT * FROM emps;
    ```

#### NOTE: PK-FK & Joins
* To join two tables they should be conceputally related on some columns. PK & FK is not mandatory.
* When we create PK & FK, internally db creates indexes on respective tables. Due to indexes searching & join operations speedup.
* Recommended to create PK & FK in tables for efficient joins.

### Subquery
* Subquery = Query inside another query.
    * Mainly -- SELECT query inside another SELECT query.

```SQL
-- find emps having sal more than avg sal of all emps.
SELECT AVG(sal) FROM emp; -- 2073.214286
SELECT * FROM emp WHERE sal > 2073.214286;

-- find emps having sal more than avg sal of all emps.
SET @avgsal = (SELECT AVG(sal) FROM emp);
SELECT @avgsal;
SELECT * FROM emp WHERE sal > @avgsal;

-- find emps having sal more than avg sal of all emps -- using subquery
SELECT * FROM emp
WHERE sal > (SELECT AVG(sal) FROM emp);
```

#### Single Row Subquery
- Inner query returns single row.

```SQL
-- find emp with max sal.
SELECT MAX(sal) FROM emp;

SELECT * FROM emp
WHERE sal = (SELECT MAX(sal) FROM emp);
```

```SQL
-- find emp with 2nd highest sal.
SELECT * FROM emp ORDER BY sal DESC LIMIT 1, 1;
-- in our data, there are 2 emps with same 2nd highest sal -- SCOTT & FORD.

-- find 2nd highest sal.
SELECT DISTINCT sal FROM emp ORDER BY sal DESC LIMIT 1, 1;

-- find emp with 2nd highest sal.
SELECT * FROM emp
WHERE sal = (SELECT DISTINCT sal FROM emp ORDER BY sal DESC LIMIT 1, 1);
```

```SQL
-- display ename, sal, avgsal of all emps.
SELECT ename, sal, (SELECT AVG(sal) FROM emp) AS avgsal FROM emp;
```

#### Multi-Row Subquery
* Inner query returns multiple rows.
* It cannot be compared directly using comparison operators (=, !=, >, <, ...).
* These results are typically compared with one of the following operators.
    - IN
    - ALL
    - ANY

```SQL
-- display emps whose sal > sal of ALL salesman.
SELECT sal FROM emp WHERE job = 'SALESMAN';
-- 1600, 1250, 1250, 1500.

SELECT * FROM emp
WHERE sal > (SELECT MAX(sal) FROM emp WHERE job = 'SALESMAN');

SELECT * FROM emp
WHERE sal > (SELECT sal FROM emp WHERE job = 'SALESMAN');
-- ERROR 1242 (21000): Subquery returns more than 1 row

SELECT * FROM emp
WHERE sal > ALL(SELECT sal FROM emp WHERE job = 'SALESMAN');
-- compares emp with ALL salesman sals. If emp sal > all 4 salesman sals then cond true.
-- sal > 1600 AND sal > 1250 AND sal > 1250 AND sal > 1500.
```

```SQL
-- find emps whose sal is less than sal of ANY salesman.
SELECT sal FROM emp WHERE job = 'SALESMAN';
-- 1600, 1250, 1250, 1500.

SELECT * FROM emp
WHERE sal < (SELECT MAX(sal) FROM emp WHERE job = 'SALESMAN');

SELECT * FROM emp
WHERE sal < (SELECT sal FROM emp WHERE job = 'SALESMAN');
-- ERROR 1242 (21000): Subquery returns more than 1 row

SELECT * FROM emp
WHERE sal < ANY(SELECT sal FROM emp WHERE job = 'SALESMAN');
-- sal < 1600 OR sal < 1250 OR sal < 1250 OR sal < 1500
```

```SQL
-- find depts which has emps.
SELECT deptno FROM emp;

SELECT * FROM dept;

SELECT * FROM dept
WHERE deptno = ANY(SELECT deptno FROM emp);
-- deptno = 10 OR deptno = 20 OR deptno = 30 OR ...

SELECT * FROM dept
WHERE deptno IN (SELECT deptno FROM emp);
-- deptno = 10 OR deptno = 20 OR deptno = 30 OR ...
```

```SQL
-- find depts which doesn't have emps.
SELECT * FROM dept
WHERE deptno NOT IN (SELECT deptno FROM emp);
```

#### Correlated Subquery
* Inner row result depends on current row of the outer query. Note: Inner query is processed for each row of the outer query.

```SQL
-- find emps whose sal is more than their dept avg sal.
SELECT e.* FROM emp e
WHERE e.sal > (SELECT AVG(sal) FROM emp WHERE deptno = e.deptno);

-- compare sal of each emp with avg sal of their job.
-- expected output: ename, job, sal, avgsal of emp's job
SELECT e.ename, e.job, e.sal, (SELECT AVG(sal) FROM emp WHERE job=e.job) avgjobsal FROM emp e;
```

```SQL
-- find depts which has emps -- using correlated subquery
SELECT * FROM dept d
WHERE d.deptno IN (SELECT deptno FROM emp WHERE deptno = d.deptno);

SELECT * FROM dept d
WHERE EXISTS (SELECT deptno FROM emp WHERE deptno = d.deptno);
-- if inner query returns non-empty set (1/more rows), condition is true.

-- find depts which doesn't have emps -- using correlated subquery
SELECT * FROM dept d
WHERE NOT EXISTS (SELECT deptno FROM emp WHERE deptno = d.deptno);
-- if inner query returns empty set, condition is true.
```
