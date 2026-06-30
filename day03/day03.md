# Database Technologies

### Q & A
* SQL is Declarative Query Language.
    * Tell what to do, NOT how to do.

### CASE ... WHEN statement
* Projection -- Computed Column

```SQL
-- display emp name, sal and category.
-- RICH: sal > 2500, POOR: sal < 1500, MIDDLEL: sal BETWEEN 1500 AND 2500.
SELECT ename, sal, CASE
WHEN sal < 1500 THEN 'POOR'
WHEN sal > 2500 THEN 'RICH'
ELSE 'MIDDLE'
END AS category
FROM emp;

-- display ename, deptno and dname.
-- 10=ACC, 20=RES, 30=SALE, 40=OPS'
-- AS is optional for computed column alias.
SELECT ename, deptno, CASE
WHEN deptno = 10 THEN 'ACC'
WHEN deptno = 20 THEN 'RES'
WHEN deptno = 30 THEN 'SALE'
ELSE 'OPS'
END dept
FROM emp;
```

### DUAL table
* DUAL table is pseudo table -- originally created by Oracle -- to fulfil SELECT query syntax FROM clause.
* SELECT ... FROM ...;

```SQL
SELECT 1 + 2 FROM DUAL;

SELECT USER(), DATABASE() FROM DUAL;

SELECT NOW() FROM DUAL;
```

* In MySQL, "FROM DUAL" is optional.
```SQL
SELECT 1 + 2;

SELECT USER(), DATABASE();

SELECT NOW();
```

### HELP command

```SQL
HELP;
-- show help of client commands

HELP SELECT;
-- SELECT command syntax help

HELP Functions;
-- Show all function categories

HELP Information Functions;
-- List of all information functions

HELP NOW;
-- Help of NOW() function
```

### SQL Functions
* MySQL has many built-in functions for various operations.
* Classification based on Input/Output rows:
    * Scalar Functions / Single Row Functions:
        - Function args -- Data from one row (1 or more columns).
        - Function output -- Single row.
        - n Rows --> Function --> n Rows
        - e.g. UPPER(), LOWER(), ...
            ```SQL
            SELECT name, UPPER(name) FROM books;
            ```
        - Typically used in projection or WHERE clause.
    * Group Functions / Aggregate Functions / Multi Row Functions:
        - Function args -- Data from multiple rows.
        - Function output -- Single value.
        - n Rows --> Function --> 1 Row
        - e.g. SUM(), AVG(), COUNT(), MAX(), MIN(), ...
        - Typically used in projection or HAVING clause.
* Classification based on Data types:
    * String Functions
    * Numeric Functions
    * List Functions
    * Date and Time Functions
    * ....

#### Information Functions

```SQL
SELECT USER();

SELECT DATABASE();

SELECT VERSION();

SELECT NOW();
```

#### String Functions

```SQL
SELECT name, UPPER(name), LOWER(name) FROM books;

SELECT name, LENGTH(name) FROM books;

SELECT ename FROM emp WHERE LENGTH(ename) = 4;
-- find emps whose name contains 4 letters

SELECT ASCII('A'), ASCII('a');

SELECT CHAR(65 USING UTF8);
```

```SQL
SELECT SUBSTRING('SunBeam', 4); -- 4th letter till end

SELECT SUBSTRING('SunBeam', 2, 4); -- from 2nd letter to next 4 letters.

SELECT SUBSTRING('SunBeam', -2); -- from 2nd last letter till end

SELECT SUBSTRING('SunBeam', -4, 2); -- from 4th last letter next 2 chars

SELECT SUBSTRING('SunBeam', 4, 0); -- empty string

SELECT SUBSTRING('SunBeam', 4, -2); -- empty string

SELECT LEFT('SunBeam', 3); -- first 3 chars

SELECT RIGHT('SunBeam', 4); -- last 4 chars

HELP MID; -- ??
```

```SQL
SELECT LPAD('SunBeam', 20, '*');

SELECT RPAD('SunBeam', 20, '*');

SELECT LPAD('SunBeam', 14, '*');

SELECT RPAD( LPAD('SunBeam', 14, '*'), 21, '*' );
```

```SQL
SELECT CONCAT('JAMES', 'BOND', 7, '1982-12-02', 65.23);

SELECT CONCAT(ename, ' works in dept ', deptno, ' as ', job) FROM emp;
-- KING works in dept 10 as PRESIDENT.
```

```SQL
SELECT LENGTH('    Sunbeam   Infotech       ');

SELECT LENGTH(TRIM('    Sunbeam   Infotech       '));
-- TRIM removes leading and trailing spaces only.

SELECT LENGTH(LTRIM('    Sunbeam   Infotech       '));

SELECT LENGTH(RTRIM('    Sunbeam   Infotech       '));
```

#### Numeric Functions

```SQL
SELECT ABS(4.5), ABS(-3.5);

SELECT POWER(2, 10);

SELECT TRUNCATE(1234.5678, 0); -- 1234

SELECT TRUNCATE(1234.5678, 2); -- 1234.56

SELECT ROUND(1234.56789, 0); -- 1235

SELECT ROUND(1234.56789, 2); -- 1234.57

SELECT ROUND(1234.56789, -1); -- 1230 (nearest multiple of 10)

SELECT ROUND(1234.56789, -2); -- 1200 (nearest multiple of 100)

SELECT ROUND(1234567.89, -3); -- 1235000 (nearest multiple of 1000)
```

```SQL
SELECT FLOOR(3.4), FLOOR(-3.4); -- returns immediately small int -- 3, -4

SELECT CEIL(3.4), CEIL(-3.4); -- returns immediately higher int -- 4, -3

SELECT FLOOR(3.0), FLOOR(-3.0), CEIL(3.0), CEIL(-3.0); 
```

#### List Functions
- Functions with variable number of args.

```SQL
SELECT CONCAT('Sunbeam', 'Infotech');

SELECT GREATEST(23, 87, 56, 64); -- return greatest value

SELECT GREATEST('JOHN', 'MILLER', 'WARD', 'KING'); -- WARD (alphabetically greatst)

SELECT LEAST(-23, 87, -56, 64); -- returns least value

SELECT COALESCE(NULL, NULL, NULL, 'Sunbeam', 123); -- returns first non-null value

SELECT COALESCE(NULL, 123, 12.34);

SELECT COALESCE(NULL, NULL, NULL);

SELECT comm, sal, COALESCE(comm, sal) FROM emp;
```

#### Null Functions

```SQL
SELECT ename, sal, comm, sal + COALESCE(comm, 0.0) AS income FROM emp;
-- display ename, sal, comm, total income of all emps

SELECT ename, sal, comm, sal + IFNULL(comm, 0.0) AS income FROM emp;
-- display ename, sal, comm, total income of all emps
-- IFNULL(value1, value2) -- returns value2 if value1 is null.

SELECT ename, sal, comm, GREATEST(sal, COALESCE(comm, 0)) FROM emp;
-- display ename, sal, comm, max of sal and comm.

SELECT ename, comm, ISNULL(comm) FROM emp;
-- if comm is null, return 1; otherwise 0.
```

#### Misc Functions
* IF(condition, expr_for_true, expr_for_false)

```SQL
SELECT ename, sal, IF(sal < 2000, 'POOR', 'RICH') FROM emp;
-- categorise emps as POOR (< 2000) and RICH (>= 2000)

SELECT IF(-4 > 0, 'POSITIVE', IF(-4 < 0, 'NEGATIVE', 'ZERO'));
-- check if number is +ve, -ve or 0.
```

#### Date & Time Functions
- NOW(), SYSDATE()
- DATE(), TIME() -- returns date and time component respectively
- YEAR(), MONTH(), DAYOFMONTH(), DAYOFWEEK(), DAYOFYEAR(), ...
- HOUR(), MINUTE(), SECOND(), ...

```SQL
SELECT NOW(), SYSDATE();

SELECT DATE(NOW()), TIME(NOW());

SELECT YEAR(NOW()), MONTH(NOW()), DAYOFMONTH(NOW()), DAYOFWEEK(NOW()), DAYOFYEAR(NOW());

SELECT HOUR(NOW()), MINUTE(NOW()), SECOND(NOW());

SELECT ename, hire FROM emp WHERE YEAR(hire) = 1982;
-- find emps hired in 1982

SELECT DATE_FORMAT(NOW(), '%W, %D %M %Y');
-- print today's date as Tuesday, 10th March 2026

SELECT DATEDIFF(NOW(), '2026-01-01');
-- diff in two dates in num of days

SELECT TIMESTAMPDIFF(MONTH, '2026-01-01', NOW());

SELECT TIMESTAMPDIFF(YEAR, '1983-09-28', NOW());

SELECT TIMESTAMPDIFF(SECOND, '1983-09-28', NOW());

SELECT ename, hire, TIMESTAMPDIFF(YEAR, hire, NOW()) exp_yrs, TIMESTAMPDIFF(MONTH, hire, NOW()) exp_mons FROM emp;

SELECT ename, hire, TIMESTAMPDIFF(YEAR, hire, NOW()) exp_yrs, TIMESTAMPDIFF(MONTH, hire, NOW()) % 12 exp_mons FROM emp;

SELECT ADDDATE(NOW(), INTERVAL 1 HOUR);

SELECT ADDDATE(NOW(), INTERVAL 10 DAY);

SELECT ADDDATE(NOW(), INTERVAL 1 MONTH);

SELECT ADDDATE(NOW(), INTERVAL 2 YEAR);

SELECT ADDDATE('2024-02-26', INTERVAL 3 DAY);

SELECT ADDDATE('2024-02-26', INTERVAL 5 DAY);
```

#### Group Functions
* Also called as Aggregate functions or Multi-row functions.
* Input values are from multiple rows (same column).
* Group functions ignore NULL values.

```SQL
SELECT * FROM emp;

SELECT sal FROM emp;

SELECT SUM(sal) FROM emp;

SELECT COUNT(sal), SUM(sal), AVG(sal), MAX(sal), MIN(sal) FROM emp;

SELECT COUNT(comm) FROM emp;

SELECT COUNT(comm), SUM(comm), AVG(comm), MAX(comm), MIN(comm) FROM emp;
```

* Cannot fetch individual column with group function.
* Cannot select single row function with group function.
* Group function cannot be used in WHERE clause.
* Cannot nest Group functions.

```SQL
SELECT ename, SUM(sal) FROM emp; -- error

SELECT LOWER(ename), MAX(sal) FROM emp; -- error

SELECT * FROM emp WHERE sal = MAX(sal); -- error 
-- find emp with MAX sal.

SELECT MAX(AVG(sal)) FROM emp; -- error
-- find max avg of salaries.
```

### GROUP BY & HAVING clause
* GROUP BY -- divides rows into groups and then group operations are performed on individual groups.
    - To summarize the data.
    - To draw meaningful charts/reports.

```SQL
SELECT ename, deptno, sal FROM emp ORDER BY deptno;

SELECT deptno, SUM(sal) FROM emp GROUP BY deptno;

SELECT deptno, COUNT(sal), SUM(sal), AVG(sal), MAX(sal), MIN(sal) FROM emp
GROUP BY deptno;

SELECT job, COUNT(empno) FROM emp
GROUP BY job;

SELECT ename, deptno, job FROM emp
ORDER BY deptno, job;

SELECT deptno, job, COUNT(empno) FROM emp
GROUP BY deptno, job;
```

```SQL
-- subjectwise total price
SELECT subject, SUM(price) FROM books
GROUP BY subject;

-- 1. any individual column to be projected must be in GROUP BY -- otherwise error.
SELECT subject, SUM(price) FROM books;

-- 2. columns in GROUP BY can be projected -- but usually not useful.
SELECT SUM(price) FROM books
GROUP BY subject;

-- deptwise jobwise total salary
SELECT deptno, job, SUM(sal) FROM emp
GROUP BY deptno, job;

SELECT deptno, AVG(sal) FROM emp
GROUP BY deptno, job;
-- not understansable output

SELECT deptno, job, AVG(sal) FROM emp
GROUP BY deptno, job;
```

* HAVING clause -- condition on group.

```SQL
-- deptwise total sal for all depts whose total is less than 10000.
SELECT deptno, SUM(sal) FROM emp
GROUP BY deptno;

SELECT deptno, SUM(sal) FROM emp
GROUP BY deptno
HAVING SUM(sal) < 10000;

-- job wise avg sal if avg is between 1000 to 2000.
SELECT job, AVG(sal) FROM emp
GROUP BY job
HAVING AVG(sal) BETWEEN 1000 AND 2000;

-- display max sal for each dept if dept has at least 5 emps.
SELECT deptno, MAX(sal) FROM emp
GROUP BY deptno
HAVING COUNT(empno) >= 5;
```

* WHERE clause
    * filtering - based on condition
    * condition on individual record/row
    * before GROUP BY
    * optional GROUP BY
* HAVING clause
    * filtering - based on condition
    * condition on group
    * after GROUP BY
    * mandatory GROUP BY
* WHERE clause should be preferred over HAVING clause -- wherever possible.
    * WHERE clause -- condition on individual row/column/scalar fn.
    * HAVING clause -- condition on group fn.

```SQL
-- display deptwise avg sal of all emps who doesn't get comm.
SELECT deptno, AVG(sal) FROM emp
WHERE comm IS NULL
GROUP BY deptno;

-- display jobwise avg sal of MANAGERs, CLERKs, and SALESMANs
SELECT job, AVG(sal) FROM emp
WHERE job IN ('MANAGER', 'CLERK', 'SALESMAN')
GROUP BY job;

SELECT job, AVG(sal) FROM emp
GROUP BY job
HAVING job IN ('MANAGER', 'CLERK', 'SALESMAN');

-- display job wise avg sal of all emps with sal more than 1000 if job has max 3 emps.
-- only display top two jobs (w.r.t avg sal)

SELECT * FROM emp
WHERE sal > 1000;

SELECT job, AVG(sal) FROM emp
WHERE sal > 1000
GROUP BY job;

SELECT job, AVG(sal) FROM emp
WHERE sal > 1000
GROUP BY job
HAVING COUNT(empno) <= 3;

SELECT job, AVG(sal) FROM emp
WHERE sal > 1000
GROUP BY job
HAVING COUNT(empno) <= 3
ORDER BY AVG(sal) DESC;

SELECT job, AVG(sal) FROM emp
WHERE sal > 1000
GROUP BY job
HAVING COUNT(empno) <= 3
ORDER BY AVG(sal) DESC
LIMIT 2;
```

### SELECT query Syntax

```SQL
SELECT cols FROM tbl
WHERE condition
GROUP BY col(s)
HAVING condition
ORDER BY col(s)
LIMIT m, n;
```

### SELECT statement execution order
1. FROM clause
2. WHERE clause
3. GROUP BY clause
4. HAVING clause
5. SELECT (projection)
6. ORDER BY clause
7. LIMIT clause

### COUNT(col) vs COUNT(*)
* COUNT(col) --> num of rows with non-null values in "col"
* COUNT(*) --> num of rows
* Recommnded to use some non-null column for counting the rows. Most common is Primary Key (Unique key with No NULL).

```SQL
INSERT INTO emp(job, sal) VALUES('ADMIN', 750.0);
INSERT INTO emp(job) VALUES(NULL);

SELECT * FROM emp;

SELECT job, COUNT(sal) FROM emp
GROUP BY job;

SELECT job, COUNT(empno) FROM emp
GROUP BY job;

SELECT job, COUNT(*) FROM emp
GROUP BY job;
```

### Transactions
* Transaction = Set of DML statements to be executed as single unit.
    * If any statement failed, all statements to be discarded.
* Syntax:
    ```SQL
    START TRANSACTION; -- beginning of tx
    DML1; ...
    DML2; ...
    DML3; ...
    ...
    COMMIT; -- make changes in tx permanent
    -- OR
    ROLLBACK; -- discard all changes in current tx
    ```

```SQL
CREATE TABLE accounts (id INT PRIMARY KEY, type VARCHAR(20), balance DOUBLE);
INSERT INTO accounts VALUES (1, 'Saving', 30000);
INSERT INTO accounts VALUES (2, 'Current', 400000);
INSERT INTO accounts VALUES (3, 'Saving', 5000);
SELECT * FROM accounts;

-- tranfer 1000 rs from acc 1 to acc 3.
START TRANSACTION;
UPDATE accounts SET balance = balance - 1000 WHERE id = 1;
UPDATE accounts SET balance = balance + 1000 WHERE id = 2;
SELECT * FROM accounts;
-- changes are visible
ROLLBACK;
SELECT * FROM accounts;
-- changes are discarded

START TRANSACTION;
UPDATE accounts SET balance = balance - 1000 WHERE id = 1;
UPDATE accounts SET balance = balance + 1000 WHERE id = 3;
SELECT * FROM accounts;
-- changes are visible
COMMIT;
SELECT * FROM accounts;
```

* Transaction will be completed due to COMMIT or ROLLBACK.
* When no explicit tx is going on, all DML operations are auto-committed -- due to MySQL default config.
    ```SQL
    SELECT @@autocommit;
    ```

* Transaction characteristics -- ACID 
    - Atomic -- All DML should be executed as single unit. Either all should be successful, or all should be discarded. Partial failure is not allowed.
    - Consistent -- After the tx, database must be in consistent state. All records must have valid/expected values. Table relations should be correct.
    - Isolated -- Multiple txs can execute concurrently (without affecting each other). The final effect of all txs should be same as executing them one after another.
    - Durable -- At the end of tx, all changes must be stored on server. No data should be lost (even in case of server crash).
