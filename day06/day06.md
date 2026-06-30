# Database Technologies

### Q & A
* Subquery performance -- Modern RDBMS
    - Single row subquery -- Executed once & result is cached for all rows of outer query.
        ```SQL
        SELECT * FROM emp WHERE sal > (SELECT AVG(sal) FROM emp);
        ```
    - Multi-Row subquery -- Executed once & result is cached for all rows of outer query.
        ```SQL
        SELECT * FROM emp
        WHERE sal > ALL(SELECT sal FROM emp WHERE job='SALESMAN');
        ```
    - Correlated subquery -- Executed once for each row of the outer query (with optimizations it can done more efficient).
        ```SQL
        SELECT e.* FROM emp e
        WHERE e.sal > (SELECT AVG(sal) FROM emp WHERE deptno = e.deptno);
        ```
        - Few db engines convert correlated subqueries into semi-join queries to execute them efficiently (when possible).
* GROUP BY
    ```SQL
    -- Error -- job in projection is possible only when job in GROUP BY.
    SELECT deptno, job, SUM(sal) FROM emp
    GROUP BY deptno;
    ```
* ORDER BY
    ```SQL
    SELECT ename, sal, deptno, job FROM emp
    ORDER BY 3, 4;
    -- sorting on column nums in projection -- 3=deptno, 4=job.
    ```
* Handle empty set
    ```SQL
    USE classwork;

    -- get emp name of dept x with highest sal -- if no emp present show null.
    (SELECT ename FROM emp WHERE deptno=40 ORDER BY sal DESC LIMIT 1)
    UNION
    (SELECT null FROM emp)
    LIMIT 1;
    ```
* Equi-joins
    ```SQL
    SELECT e.ename, d.dname FROM emp e
    INNER JOIN dept d ON e.deptno = d.deptno;
    -- ON e.deptno = d.deptno -- condition is == ... Equi-join
    ```
    * ON e.deptno > d.deptno -- condition is not == ... Non-Equi-join
* Joins vs Set operators
    * Joins -- On columns from two tables.
    * Set Ops -- On Rows output from two queries. 

### Subqueries

#### Subqueries in DML
- Outer query is DML query & Inner query is SELECT.

```SQL
-- delete the dept which doesn' have emps
SELECT * FROM dept
WHERE deptno NOT IN (SELECT deptno FROM emp);

DELETE FROM dept
WHERE deptno NOT IN (SELECT deptno FROM emp);
-- Okay -- deletes dept 40.

SELECT * FROM dept;

-- increase sal of all emps by 100 if their sal is less than avg sal of all emps.
SELECT * FROM emp
WHERE sal < (SELECT AVG(sal) FROM emp);

UPDATE emp SET sal = sal + 100
WHERE sal < (SELECT AVG(sal) FROM emp);
-- Error in MySQL -- Inner query cannot be on the same table on which DML is performed (in outer query).
```

#### Derived Tables
* Derived Table = Subquery in FROM clause.

```SQL
-- categorize emps as POOR (sal < 1500), RICH (sal > 2500), MIDDLE (sal BETWEEN 1500 AND 2500). Count num of emps in each category.
SELECT empno, ename, sal, CASE
WHEN sal < 1500 THEN 'POOR'
WHEN sal > 2500 THEN 'RICH'
ELSE 'MIDDLE'
END category
FROM emp;

SELECT category, COUNT(empno) cnt 
FROM (SELECT empno, ename, sal, CASE
WHEN sal < 1500 THEN 'POOR'
WHEN sal > 2500 THEN 'RICH'
ELSE 'MIDDLE'
END category
FROM emp) AS tbl
GROUP BY category;
```

```SQL
-- find emp with max sal in each dept -- using subquery
SELECT e.* FROM emp e 
WHERE e.sal = (SELECT MAX(sal) FROM emp WHERE deptno = e.deptno);

-- find emp with max sal in each dept -- using derived table
SELECT deptno, MAX(sal) maxsal FROM emp
GROUP BY deptno;

SELECT e.* FROM emp e
INNER JOIN (SELECT deptno, MAX(sal) maxsal FROM emp
GROUP BY deptno) AS md ON e.deptno = md.deptno
WHERE e.sal = md.maxsal;
```

#### CTE -- Common Table Expressions
* Simplified (More readable) way of using derived tables.

```SQL
-- categorywise emp count
WITH emp_category AS (
SELECT empno, ename, sal, CASE
WHEN sal < 1500 THEN 'POOR'
WHEN sal > 2500 THEN 'RICH'
ELSE 'MIDDLE'
END category
FROM emp
)
SELECT category, COUNT(empno) cnt FROM emp_category
GROUP BY category;

-- deptwise max sal
WITH dept_maxsal AS (
SELECT deptno, MAX(sal) maxsal FROM emp
GROUP BY deptno
)
SELECT e.* FROM emp e
INNER JOIN dept_maxsal md ON e.deptno = md.deptno
WHERE e.sal = md.maxsal;
```

### Database Design
* To design database -- requirement understanding/analysis
* Then design ...
    * Conceptual data model -- Entities and their relations
    * Logical data model -- Table structures (Entity attributes, Relations) + Normalization
    * Physical data model -- Data types, Indexes, Optimizations, ...

### Normalization
* **Normalization** is the process of designing database tables properly by organizing:
    * Tables
    * Structure
    * Data types
    * Column widths
    * Constraints
    * Relationships

#### Goals of Normalization
* Create an **efficient table structure**
* Avoid **data redundancy** (unnecessary duplication of data) to save disk space
* Reduce **data anomalies**:
  * Insert anomaly
  * Update anomaly
  * Delete anomaly
* Design tables based on **input/transaction perspective**
* Use **user requirements** as the basis
* It is a **part of the software design phase**

#### Transaction-Based View
* View the entire application **transaction by transaction**
* Normalize **each transaction separately**

#### Examples of Transactions
* **Banking System**
    * Open New Account
    * Deposit Amount
    * Withdraw Amount
* **Railway Reservation System**
    * Reservation
    * Cancellation
* **Online Shopping System**
    * Customer Order
    * Stock Update
    * Add New Product

#### Preparing for Normalization
1. For a given **transaction**, list **all fields (columns)** required.
2. Ensure **atomicity** (each column should contain indivisible values).
3. Write a **general description of each field** and its properties.
4. Initially, assume **one single table containing all columns**.
5. Give a **meaningful name** to the table.
6. Assign **data types and widths** to all columns based on field properties.
7. **Remove computed/derived columns** (values that can be calculated).
8. Assign a **Primary Key (PK)** to the table.

At this stage, the data is in **Unnormalized Form (UNF)**.

#### UNF (Unnormalized Form)

* UNF is the **starting point of normalization**.
* Problems that may exist in UNF:
    * **Insert anomaly**
    * **Update anomaly**
    * **Delete anomaly**

#### Step 1: First Normal Form (1NF)

**Rule:**
Remove **repeating groups** and ensure **atomic values**.

**Steps:**

1. Identify **repeating groups** of columns.
2. Move repeating groups to a **new table**.
3. The **key elements** of the repeating group become the **Primary Key of the new table**.
4. Optionally add the **Primary Key of the original table** to the new table to form a **Composite Primary Key**.

Repeat these steps until **no repeating groups remain**.

Result:

* Table is in **First Normal Form (1NF)**
* **One-to-Many (1:N) relationship** is created between tables
* Tables may have **Composite Primary Keys**

#### Step 2: Second Normal Form (2NF)

**Rule:**
Remove **partial dependency** from tables that have a **Composite Primary Key**.

**Steps:**

1. Examine tables with **Composite Primary Keys**.
2. Identify **non-key columns** that depend on **only part of the composite key**.
3. Move those columns to a **new table**.
4. The column(s) on which they depend become the **Primary Key of the new table**.

Repeat until **all non-key columns depend on the entire composite key**.

Result:

* Table is in **Second Normal Form (2NF)**
* **Many-to-Many (M:N) relationships** may be resolved through separate tables
* **Partial dependencies are removed**

#### Step 3: Third Normal Form (3NF)

**Rule:**
Remove **transitive dependency** (non-key columns depending on other non-key columns).

**Steps:**

1. Examine **non-key columns** for **inter-dependencies**.
2. If a non-key column depends on another **non-key column** (but not on primary key), move it to a **new table**.
3. The related column becomes the **Primary Key of the new table**.
4. Keep this **Primary Key as a Foreign Key** in the original table to maintain the relationship.

Repeat until **all non-key columns depend only on the Primary Key**.

Result:

* Table is in **Third Normal Form (3NF)**
* **Transitive dependencies are removed**
* Improves **data consistency**

#### BCNF / 4NF (Advanced Normalization)

Purpose:

* Further improve **data consistency**
* Prevent **incorrect data entry**

Approach:

* Create **separate reference tables** for **well-known or fixed data**
  (Example: City, Country, Product Category, etc.)

Benefits:

* Users enter **minimal data**
* Data is selected from **predefined valid values**
* Improves **data integrity and consistency**


#### Denormalization
* Denormalization is a database optimization technique that intentionally adds redundant data to a normalized database to reduce complex joins and speed up read-intensive queries.
* e.g. Add Bill Total in Orders Table, so that Citywise total business can be calculated with minimal table joins.

### Views
* View -- Represents View (Projection) of Table(s).
* Depends on SELECT statement. You can select one/more columns (including computed columns) and/or one/more rows.
* View doesn't have any storage (data is not stored on disk). Only View's SELECT query is stored in databases' metadata.
* Syntax:
    ```SQL
    CREATE VIEW viewname AS SELECT ...;

    SHOW FULL TABLES;

    SELECT ... FROM viewname ...;
    -- may perform DML operations on some views;

    DROP VIEW viewname;
    ```
* Examples:

```SQL
USE classwork;

CREATE VIEW v1_emp AS
SELECT ename, job, deptno, sal, sal * 0.5 AS da  FROM emp;

SHOW FULL TABLES;

DESCRIBE v1_emp;

SELECT * FROM v1_emp;

SELECT deptno, SUM(sal), SUM(da) FROM v1_emp
GROUP BY deptno;
```

```SQL
CREATE VIEW v2_emp AS
SELECT empno, ename, deptno, sal FROM emp WHERE sal < 1000;

SELECT * FROM v2_emp;

INSERT INTO v2_emp VALUES (1000, 'JOHN', 30, 500);

SELECT * FROM v2_emp;

INSERT INTO v2_emp VALUES (1001, 'DAGNY', 30, 1100);
-- try to insert row, violating WHERE clause
-- by default WHERE clause is not checked -- INSERT will be done.

SELECT * FROM v2_emp;
-- new row not visible -- due to WHERE clause in SELECT

SELECT * FROM emp;
-- new row is visible here
-- not consistent -- from limited view, no one should be allowed to perform ops violating base condition

DROP VIEW v2_emp;
-- only drops view -- data in main table is not affected.
```

* `WITH CHECK OPTION` will check the WHERE clause condition on each DML operation. And if WHERE clause is violated, then the DML operation fails.

```SQL
CREATE VIEW v3_emp AS
SELECT empno, ename, deptno, sal FROM emp WHERE sal < 1000
WITH CHECK OPTION;

SELECT * FROM v3_emp;

INSERT INTO v3_emp VALUES (1003, 'JIM', 30, 400);

INSERT INTO v3_emp VALUES (1002, 'JANE', 30, 1200);
-- Error: CHECK OPTION failed 'classwork.v3_emp'
```

* View Types:
    * Complex View: SELECT query is producing columns which are computed (not present in original table). It may contain joins, subqueries, grouping, etc. DML operations cannot be performed on Complex Views.
    * Simple View: SELECT query only selecting columns/rows from original table - not computing columns dynamically. DML operations can be performed on such views.

```SQL
CREATE VIEW v4_emp AS
SELECT job, SUM(sal) total, AVG(sal) avgsal, MAX(sal) maxsal, MIN(sal) minsal FROM emp
GROUP BY job;

SELECT * FROM v4_emp;

SELECT * FROM v4_emp
WHERE avgsal > 2500.0;

SELECT * FROM v4_emp
ORDER BY total DESC;

INSERT INTO v4_emp VALUES ('ADMIN', 4000, 2000, 2000, 2000);
-- Error: v4_emp is complex view (the columns present in main table).
```

* Applications
    * Security -- Hide part of table (rows/cols).
    * Hide source of the table (CREATE TABLE).
    * Simplify the complex queries.
        ```SQL
        CREATE VIEW v_emp_category AS
        SELECT empno, ename, sal, CASE
        WHEN sal < 1500 THEN 'POOR'
        WHEN sal > 2500 THEN 'RICH'
        ELSE 'MIDDLE'
        END category
        FROM emp;

        SELECT * FROM v_emp_category;

        SELECT category, COUNT(empno) FROM v_emp_category
        GROUP BY category;
        ```

### ALTER TABLE
* DDL statement -- To modify table structure.
    * Add new column -- ALTER TABLE tablename ADD colname TYPE;
        ```SQL
        ALTER TABLE dept ADD descr VARCHAR(50);

        DESCRIBE dept;

        SELECT * FROM dept; -- newly added column will have all NULLs
        ```
    * Rename column -- ALTER TABLE tablename RENAME COLUMN oldcolname TO newcolname;
        ```SQL
        ALTER TABLE dept RENAME COLUMN descr TO description;

        DESCRIBE dept;
        ```
    * Change column data type -- ALTER TABLE tablename CHANGE colname colname NEW-TYPE;
        * Ensure data compatibility and/or data length before changing type.
        ```SQL
        ALTER TABLE dept CHANGE description description VARCHAR(100);

        DESCRIBE dept;
        ```
    * Delete existing column -- ALTER TABLE tablename DROP COLUMN colname;
        ```SQL
        ALTER TABLE dept DROP COLUMN description;

        DESCRIBE dept;     
        ```
    * Add PK/FK to the table
        ```SQL
        ALTER TABLE dept ADD PRIMARY KEY (deptno);

        ALTER TABLE dept ADD UNIQUE (dname);

        ALTER TABLE emp DROP PRIMARY KEY;

        ALTER TABLE emp ADD PRIMARY KEY (empno, ename);
        ```
* Not advised to perform ALTER TABLEs on production database frequently.
* Feature should be used thoughtfully -- rarely.

### PSM - Persistent Stored Module
* SQL/PSM is standard for MySQL (RDBMS) Programming.
* PSM Block -- One more SQL statements with programming constructs (e.g. variable, if-else, loops, ...).
* Inspired from Oracle -- PL-SQL.
* SQL/PSM is ANSI standardized (approx 1992).
* PSM Programs:
    - Stored Procedure - Functions not returning values (like void fn in C).
    - Function - Functions returning some value (like non-void fn in C)..
    - Trigger - Special programs auto-executed upon DML operations.
* PSM Programs created by the user/programmer and stored in server in compiled form.
* Whenever programs are called/executed, they run very fast.

### Stored Procedure

```SQL
DELIMITER $$

CREATE PROCEDURE proc_name(p1 TYPE1, p2 TYPE2, ...)
BEGIN
    SQL_STMT1;
    SQL_STMT2;
    SQL_STMT3;
END;
$$

DELIMITER ;
```

```SQL
CALL proc_name(arg1, arg2, ...);
```

* Example1:

```SQL
-- SP for addition of two numbers.
DELIMITER $$

CREATE PROCEDURE sp_add(p_n1 INT, p_n2 INT)
BEGIN
    DECLARE v_res INT;
    SET v_res = p_n1 + p_n2;
    SELECT p_n1 AS n1, p_n2 AS n2, v_res AS result;
END;
$$

DELIMITER ;
```
```SQL
CALL sp_add(22, 7);
CALL sp_add(27, 9);
```

* Example2:
```SQL
DROP TABLE IF EXISTS results;
CREATE TABLE results (v1 DOUBLE, v2 VARCHAR(100));
```

```SQL
DELIMITER $$

CREATE PROCEDURE sp_subtract(p_n1 INT, p_n2 INT)
BEGIN
    DECLARE v_res INT;
    DECLARE v_remark VARCHAR(100);
    SET v_res = p_n1 - p_n2;
    SET v_remark = CONCAT(p_n1, ' - ', p_n2);
    INSERT INTO results VALUES (v_res, v_remark);
END;
$$

DELIMITER ;
```

```SQL
CALL sp_subtract(22, 7);

SELECT * FROM results;
```