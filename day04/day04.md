# Database Technologies

### Setup
> mysql -u d0_12345_nilesh --system-command=ON -pNilesh@123 classwork

```SQL
SELECT DATABASE();

DELETE FROM emp WHERE empno IS NULL;

SELECT * FROM emp;
```

### Q & A
* DISTINCT keyword with CONCAT.
    ```SQL
    SELECT CONCAT(DISTINCT deptno) FROM emp;
    ```
* DISTINCT with COUNT.
    ```SQL
    SELECT COUNT(DISTINCT job) FROM emp;
    -- count of unique jobs
    ```
* Change Gender.
    ```SQL
    CREATE TABLE people (name VARCHAR(20), gender CHAR(1));
    INSERT INTO people VALUES ('P1', 'M'), ('P2', 'F'), ('P3', 'M'), ('P4', 'F');
    
    SELECT * FROM people;

    UPDATE people SET gender=IF(gender='M', 'F', 'M');

    SELECT * FROM people;

    UPDATE people SET gender=(CASE
    WHEN gender='M' THEN 'F'
    WHEN gender='F' THEN 'M'
    ELSE 'X'
    END);

    SELECT * FROM people;
    ```
* Experience in years, months and days.
    ```SQL
    SELECT ename, hire,
    TIMESTAMPDIFF(YEAR, hire, NOW()) yrs,
    TIMESTAMPDIFF(MONTH, hire, NOW()) % 12 mths
    FROM emp;

    SELECT ename, hire,
    TIMESTAMPDIFF(YEAR, hire, NOW()) yrs,
    MOD(TIMESTAMPDIFF(MONTH, hire, NOW()), 12) mths
    FROM emp;

    SELECT ename, hire,
    TIMESTAMPDIFF(YEAR, hire, NOW()) yrs,
    TIMESTAMPDIFF(MONTH, hire, NOW()) % 12 mths,
    ADDDATE(hire, INTERVAL TIMESTAMPDIFF(YEAR, hire, NOW()) YEAR)
    FROM emp;

    SELECT ename, hire,
    TIMESTAMPDIFF(YEAR, hire, NOW()) yrs,
    TIMESTAMPDIFF(MONTH, hire, NOW()) % 12 mths,
    TIMESTAMPDIFF(DAY,
                    ADDDATE(
                        ADDDATE(hire, INTERVAL TIMESTAMPDIFF(YEAR, hire, NOW()) YEAR),
                        INTERVAL TIMESTAMPDIFF(MONTH, hire, NOW()) % 12 MONTH
                    ),
                NOW()) dys
    FROM emp;

    SELECT ename, hire,
    TIMESTAMPDIFF(YEAR, hire, NOW()) yrs,
    TIMESTAMPDIFF(MONTH, hire, NOW()) % 12 mths,
    TIMESTAMPDIFF(DAY,
                    ADDDATE(
                        ADDDATE(hire, INTERVAL TIMESTAMPDIFF(YEAR, hire, NOW()) YEAR),
                        INTERVAL TIMESTAMPDIFF(MONTH, hire, NOW()) % 12 MONTH
                    ),
                NOW()) dys
    FROM emp;
    ```

### Transactions
* Tx = Set of DML queries executed as single unit. 
    * START TRANSACTION; -- begin new tx
    * COMMIT; -- make changes permanent
    * ROLLBACK; -- discard changes
* Tx is only for DML operations. If any DDL query is executed during tx, the current tx is auto-committed and then the DDL is executed.
    ```SQL
    SELECT * FROM accounts;
    -- transfer 2000 from acc 1 to acc 3.
    START TRANSACTION;
    UPDATE accounts SET balance = balance - 2000 WHERE id = 1;
    UPDATE accounts SET balance = balance + 2000 WHERE id = 2;
    SELECT * FROM accounts;
    CREATE TABLE test3(v1 DOUBLE, v2 VARCHAR(100)); -- current tx is committed. then new table created.
    ROLLBACK; -- has no DMLs to discard (all changes already committed)
    SELECT * FROM accounts;
    ```
* Txs are Isolated. Changes in one tx are not visible to another tx (by default).
    ```SQL
    START TRANSACTION;
    UPDATE accounts SET balance = balance - 3000 WHERE id = 1;
    UPDATE accounts SET balance = balance + 3000 WHERE id = 3;
    -- changes are visible in current tx, but not in other txs (see screenshot).
    COMMIT;
    -- changes are visible to all clients.
    ```

#### @@autocommit
* In MySQL, by default autocommit is true (1). Each DML operation is immediately completed (changes are permanent). Internally it consider it as a tx with single DML.
    ```SQL
    SELECT @@autocommit; -- 1

    -- START TRANSACTION; (implicit)
    UPDATE accounts SET balance = 40000 WHERE id = 1;
    -- COMMIT; (implicit)
    ```
* Programmer can set autocommit to false, so that each DML operation will be in some tx.
    ```SQL
    SET @@autocommit = 0;
    SELECT @@autocommit; -- 0
    UPDATE accounts SET balance = 50000 WHERE id = 1; -- in tx
    SELECT * FROM accounts;
    COMMIT; -- you need to do COMMIT explicit to make changes permanent
    -- immediately a new tx is started
    UPDATE accounts SET balance = 45000 WHERE id = 1; -- in new tx
    SELECT * FROM accounts;
    ROLLBACK; -- you may discard the changes.
    SELECT * FROM accounts;
    ```

    ```SQL
    SET @@autocommit = 1;
    ```

* Commonly `SET @@autocommit = 0;` can be configured in MySQL settings, so that this setting is applicable for every new session.

#### Savepoints

```SQL
START TRANSACTION;  -- new tx

DML1;
DML2;
-- DML1 & 2 are correct (verified)
SAVEPOINT sa1; -- save the current state in tx

DML3;
DML4;
-- DML3 & 4 are mistakes
ROLLBACK TO sa1; -- restore changes back to saved state sa1 i.e. discard all DMLs after sa1
-- NOTE: current tx is not completed yet.1

DML5;
DML6;
-- DML5 & 6 are correct (verified)
COMMIT; -- commit the DMLs -- 1, 2, 5, 6
```

```SQL
START TRANSACTION;  -- new tx

DML1;
DML2;
SAVEPOINT sa1; -- save the current state in tx

DML3;
DML4;
SAVEPOINT sa2; -- save the current state in tx

DML5;
DML6;
ROLLBACK TO sa1; -- restore the saved db state sa1
-- all DMLs after sa1 are discarded
-- it will release both savepoints sa1 & sa2.

COMMIT; -- commit the DMLs -- 1 & 2
```

### Row Locking
* When DML operations are performed (in tx), internally database locks the affected rows, so that they will not be modified by other tx. Other tx trying modify the same rows, will be blocked until locking tx is completed (commit or rollback).
* If the locking tx is not completed for longer duration, the other tx (trying modify affected rows) will fail with timeout error. Its changes are discarded.
* This is default behaviour implemented in all modern RDBMS (including MySQL 8.x+ InnoDB engine).
* This Locking is called as "Optimistic Locking". It is implemented by databases considering the conflicts are rare.
* NOTE: The specific rows will be locked if WHERE clause uses indexed columns. If column is not indexed, multiple rows in the table will be locked - in MySQL.
* Refer screenshots -- for demo.

* If conflicts are not rare (more chances e.g. booking systems), then programmer should explicitly lock the rows before actually updating them. This is called as "Pessimistic Locking". It is done using `FOR UPDATE` suffix in SELECT query.
    ```SQL
    START TRANSACTION;

    SELECT * FROM accounts WHERE id = 1 FOR UPDATE;
    -- locked for next update/delete of acc 1.
    
    UPDATE accounts SET balance = 40000 WHERE id = 1;

    COMMIT; -- OR ROLLBACK;
    -- row will be unlocked
    ```
* Actual practical -- Refer screenshots.

* Exclusive Lock i.e. X-lock i.e. Write Lock
    * Default locking or `FOR UPDATE` locking
* Shared Lock i.e. S-lock i.e. Read lock
    * `FOR SHARE` suffix in SELECT query.
    * Lock the rows for reading -- all clients can read the rows but no one can modify it.

### Internals of Tx
* Txs are isolated -- changes done in one tx are not visible another tx.
* If Tx is updating rows that are already modifyed in another tx -- it will be blocked until first tx is completed i.e. Row locking.

### Joins
* Getting data from multiple tables in single SELECT statement.
* RDBMS -- Relational DBMS
    - Relation -- Table
    - Tables are related to each other.
        - e.g. students enrolled in courses.
        - courses -- id, name
        - students -- roll, name, marks, course_id

#### Table relations
- One to Many and Many to One
    - e.g. One To Many --> 1 dept has many emps.
    - e.g. Many To One --> many emps in 1 dept.
    - Table structure:
        - depts (parent) -- dept_id, dept_name
        - emps (child) -- emp_id, emp_name, ..., dept_id
- One to One
    - e.g. 1 emp has 1 permanent address.
    - Table structure:
        - emps -- emp_id, emp_name, ...
        - addr -- emp_id, city, pin, ...
- Many to Many
    - e.g. 1 emp has many meetings + 1 meeting has many emps.
    - Table structure:
        - emps -- emp_id, emp_name, ...
        - meetings -- meet_id, topic, ...
        - emp_meetings (aux table) -- emp_id, meet_id, ...

```SQL
-- with root login
CREATE DATABASE joins;

USE joins;

SOURCE /path/to/joins.sql

GRANT ALL ON joins.* TO 'd0_12345_nilesh'@'localhost';

EXIT;
```

#### Joins

```SQL
-- with user login

USE joins;

SHOW TABLES;

SELECT * FROM emps;

SELECT * FROM depts;

SELECT e.ename, d.dname FROM emps e
CROSS JOIN depts d;

SELECT e.ename, d.dname FROM emps e
INNER JOIN depts d ON e.deptno = d.deptno;

SELECT e.ename, d.dname FROM emps e
LEFT OUTER JOIN depts d ON e.deptno = d.deptno;

SELECT e.ename, d.dname FROM emps e
RIGHT OUTER JOIN depts d ON e.deptno = d.deptno;

SELECT e.ename, d.dname FROM emps e
FULL OUTER JOIN depts d ON e.deptno = d.deptno;
```

* Self Join
```SQL
SELECT e.ename, m.ename AS mname FROM emps e
INNER JOIN emps m ON e.mgr = m.empno;

SELECT e.ename, m.ename AS mname FROM emps e
LEFT OUTER JOIN emps m ON e.mgr = m.empno;
```

```SQL

-- emp is attending meeting. display ename and meeting no.
SELECT e.ename, em.meetno FROM emps e
INNER JOIN emp_meeting em ON e.empno = em.empno;

-- emp is attending meeting. display ename and meeting topic.
SELECT e.ename, em.meetno, m.topic FROM emps e
INNER JOIN emp_meeting em ON e.empno = em.empno
INNER JOIN meeting m ON em.meetno = m.meetno;

-- each emp is representing his dept. display ename and dname.
SELECT e.ename, d.dname FROM emps e
INNER JOIN depts d ON e.deptno = d.deptno;

-- emp emp is working in some dept from his home. display ename, dname, and his tal.
SELECT e.ename, d.dname, a.tal FROM emps e
INNER JOIN depts d ON d.deptno = e.deptno
INNER JOIN addr a ON a.empno = e.empno;

SELECT e.ename, d.dname, a.tal FROM emps e
LEFT OUTER JOIN depts d ON d.deptno = e.deptno
INNER JOIN addr a ON a.empno = e.empno;

-- emp travelling from his home to attend metings. display ename, his addr, and meeting topic.
SELECT e.ename, m.topic, a.tal FROM emps e
INNER JOIN emp_meeting em ON e.empno = em.empno
INNER JOIN meeting m ON em.meetno = m.meetno
INNER JOIN addr a ON a.empno = e.empno;

-- emp travelling from his home to attend metings and represening his dept there. display ename, his addr, meeting topic and dname.
SELECT e.ename, m.topic, a.tal, d.dname FROM emps e
INNER JOIN emp_meeting em ON e.empno = em.empno
INNER JOIN meeting m ON em.meetno = m.meetno
INNER JOIN addr a ON a.empno = e.empno
INNER JOIN depts d ON d.deptno = e.deptno;

SELECT e.ename, m.topic, a.tal, d.dname FROM emps e
INNER JOIN emp_meeting em ON e.empno = em.empno
INNER JOIN meeting m ON em.meetno = m.meetno
INNER JOIN addr a ON a.empno = e.empno
LEFT OUTER JOIN depts d ON d.deptno = e.deptno;

```

```SQL
-- display emp names and their tals living in Satara dist.
SELECT e.ename, a.tal, a.dist FROM emps e
INNER JOIN addr a ON a.empno = e.empno;

SELECT e.ename, a.tal, a.dist FROM emps e
INNER JOIN addr a ON a.empno = e.empno
WHERE a.dist = 'Satara';

-- count num of emps in each dist.
SELECT a.dist, COUNT(e.empno) cnt FROM emps e
INNER JOIN addr a ON e.empno = a.empno
GROUP BY a.dist;

-- count num of emps in each dist. only show dist having multiple emps.
SELECT a.dist, COUNT(e.empno) cnt FROM emps e
INNER JOIN addr a ON e.empno = a.empno
GROUP BY a.dist
HAVING COUNT(e.empno) > 1;

-- count num of emps in each dist. display dist with highest num of emps.
SELECT a.dist, COUNT(e.empno) cnt FROM emps e
INNER JOIN addr a ON e.empno = a.empno
GROUP BY a.dist
ORDER BY COUNT(e.empno) DESC
LIMIT 1;
```

```SQL
USE classwork;

SELECT * FROM emp;

SELECT * FROM dept;

-- display num of CLERKs in each dept.
SELECT d.dname, e.ename FROM emp e
INNER JOIN dept d ON e.deptno = d.deptno;

SELECT d.dname, COUNT(e.empno) cnt FROM emp e
INNER JOIN dept d ON e.deptno = d.deptno
GROUP BY d.dname;

SELECT d.dname, COUNT(e.empno) cnt FROM emp e
INNER JOIN dept d ON e.deptno = d.deptno
WHERE e.job = 'CLERK'
GROUP BY d.dname;
```

```SQL
CREATE TABLE tbl1 (c1 INT);
CREATE TABLE tbl2 (c2 INT);

INSERT INTO tbl1 VALUES (1), (1), (1), (null), (2);
INSERT INTO tbl2 VALUES (1), (1), (null), (null), (3);

SELECT t1.c1, t2.c2 FROM tbl1 t1
INNER JOIN tbl2 t2 ON t1.c1 = t2.c2;

SELECT t1.c1, t2.c2 FROM tbl1 t1
LEFT OUTER JOIN tbl2 t2 ON t1.c1 = t2.c2;

SELECT t1.c1, t2.c2 FROM tbl1 t1
RIGHT OUTER JOIN tbl2 t2 ON t1.c1 = t2.c2;

SELECT t1.c1, t2.c2 FROM tbl1 t1
FULL OUTER JOIN tbl2 t2 ON t1.c1 = t2.c2;

SELECT t1.c1, t2.c1 FROM tbl1 t1
INNER JOIN tbl1 t2 ON t1.c1 = t2.c1;
```







