# Database Technologies

### Triggers
* To call SP -- `CALL sp_name(args);`
* To call FN -- `SELECT fn_name(args) ...;`
* Triggers are not called explicitly; they are auto-executed. Their execution is triggerd on given DML operation.
* Trigger types -- BEFORE/AFTER ... DML op
    * BEFORE INSERT
    * AFTER INSERT
    * BEFORE UPDATE
    * AFTER UPDATE
    * BEFORE DELETE
    * AFTER DELETE
* All major databases support triggers. But small RDBMS don't support e.g. SQLite, MS-Access, ...
* Trigger is SQL/PSM program. Its implementation syntax is similar to SP & Fns. You cannot COMMIT or ROLLBACK in triggers.
* Syntax:
    ```SQL
    DELIMITER $$

    CREATE TRIGGER trig_name
    AFTER|BEFORE dml_op ON table_name
    FOR EACH ROW
    BEGIN
        -- one or more sql stmts
    END;
    $$

    DELIMITER ;
    ```
* No explicit args for the triggers, but trigger have two implicit args.
    * NEW --> NEW data row (after DML operation) -- UPDATE, INSERT op
    * OLD --> OLD data row (before DML operation) -- UPDATE, DELETE op
* Applications
    * Log of DML operations (Audit Trails)
    * Data cleaning or data validation before INSERT/UPDATE operation
    * Backup (Shadow) table -- Every new record/changes (INSERT/UPDATE) to be copied in other table.
    * History table -- While deleting record it can be copied into other table.
* Example 1: Log emp sal change into "results" table.
    ```SQL
    DELIMITER $$

    CREATE TRIGGER trig_empsalchange
    AFTER UPDATE ON emp
    FOR EACH ROW
    BEGIN
        DECLARE v_remark VARCHAR(80);
        IF OLD.sal != NEW.sal THEN
            SET v_remark = CONCAT(OLD.sal, ' -> ', NEW.sal, ' on ', NOW());
            INSERT INTO results VALUES(OLD.empno, v_remark);
        END IF;
    END;
    $$

    DELIMITER ;
    ```
    ```SQL
    TRUNCATE results;

    UPDATE emp SET sal = sal + 100 WHERE empno = 7900;
    SELECT * FROM results;

    UPDATE emp SET sal = sal + 50 WHERE job = 'MANAGER';
    SELECT * FROM results;
    ```
* Example 2: Validate that the new sal > 0.
    ```SQL
    DROP TRIGGER IF EXISTS trig_validatesal;

    DELIMITER $$

    CREATE TRIGGER trig_validatesal
    BEFORE UPDATE ON emp
    FOR EACH ROW
    BEGIN
        IF NEW.sal <= 0 THEN
            SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT='Emp sal cannot be negative.';
        END IF;
    END;
    $$

    DELIMITER ;
    ```
    ```SQL
    UPDATE emp SET sal = 1000.0 WHERE empno = 7900;
    UPDATE emp SET sal = -200.0 WHERE empno = 7900;
    SELECT * FROM results;

    UPDATE emp SET sal = -100.0 WHERE empno = 7900;
    SELECT * FROM results;
    ```
* Triggers are executed in the same transaction in which the DML operation is executing. If operation or trigger fails, the transaction can be rollbacked (i.e. all changes discarded).
* Example 3 - Update bank balance upon transaction.
    ```SQL
    UPDATE accounts SET balance = 0;

    CREATE TABLE transactions(id INT PRIMARY KEY AUTO_INCREMENT, acc_id INT REFERENCES accounts(id), tx_type VARCHAR(20), tx_time DATETIME, amount DOUBLE);
    ```

    ```SQL
    DELIMITER $$

    CREATE TRIGGER trig_updatebalance
    AFTER INSERT ON transactions
    FOR EACH ROW
    BEGIN
        IF NEW.tx_type = 'Deposit' THEN
            UPDATE accounts SET balance = balance + NEW.amount WHERE id = NEW.acc_id;
        ELSEIF NEW.tx_type = 'Withdraw' THEN
            UPDATE accounts SET balance = balance - NEW.amount WHERE id = NEW.acc_id;
        END IF;
    END;
    $$

    DELIMITER ;
    ```

    ```SQL
    INSERT INTO transactions VALUES (default, 1, 'Deposit', NOW(), 3000);

    INSERT INTO transactions VALUES (default, 1, 'Withdraw', NOW(), 2000);
    ```
* Example 4 - Raise error if account balance is less than zero.
    ```SQL
    DELIMITER $$

    CREATE TRIGGER trig_checkbalance
    BEFORE UPDATE ON accounts
    FOR EACH ROW
    BEGIN
        IF NEW.balance < 0 THEN
            SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Insufficient balance.';
        END IF;
    END;
    $$

    DELIMITER ;
    ```
    ```SQL
    INSERT INTO transactions VALUES (default, 1, 'Withdraw', NOW(), 500.0);
    SELECT * FROM transactions;
    SELECT * FROM accounts;

    INSERT INTO transactions VALUES (default, 1, 'Withdraw', NOW(), 700.0); -- error: Insufficient balance.
    SELECT * FROM transactions;
    SELECT * FROM accounts;
    ```
* Execution of a trigger may cause execution of another trigger e.g. trig_updatebalance cause execution of trig_checkbalance. This is cascading triggers.
* In MySQL, no limit of trigger cascade i.e. trig1 --> trig2 --> trig3 --> ...
* Cascading trigger is useful to implement complex business logic/flow.
* If triggers to execute in circular fashion (e.g. t1 -> t2 -> t3 -> t1), then MySQL raise error -- Mutating trigger error. This prevents infinite loop and it auto-rollbacks the transaction.

### Indexes
* Indexes on db tables are used to speedup search operations (WHERE clause).
* Types of indexes:
    - Simple/Regular Index
    - Composite Index
    - Unique Index
* Syntax:
    > CREATE INDEX idx_name ON tablename(colname ASC|DESC);
* Simple Index
    ```SQL
    DESC books;
    SELECT * FROM books;

    SELECT * FROM books WHERE name = 'C++ Primer';
    -- by default db engines performs full table scan to find the record.

    EXPLAIN ANALYZE
    SELECT * FROM books WHERE name = 'C++ Primer';
    ```
    ```SQL
    CREATE INDEX idx_books_name ON books(name);

    SELECT * FROM books WHERE name = 'C++ Primer';

    EXPLAIN ANALYZE
    SELECT * FROM books WHERE name = 'C++ Primer';
    -- Index lookup -- makes WHERE clause execution much faster.
    ```
* Simple Index
    ```SQL
    -- speedup search by job in emp table
    EXPLAIN ANALYZE
    SELECT * FROM emp WHERE job = 'MANAGER';

    CREATE INDEX idx_emp_job ON emp(job ASC);

    EXPLAIN ANALYZE
    SELECT * FROM emp WHERE job = 'MANAGER';
    ```
    ```SQL
    SHOW INDEXES FROM emp;
    ```
* Composite Index
    ```SQL
    EXPLAIN ANALYZE
    SELECT * FROM books
    WHERE subject='C Programming' AND author='Yashwant Kanetkar';

    CREATE INDEX idx_books_sub_author ON books (subject ASC, author ASC);

    SELECT * FROM books
    WHERE subject='C Programming' AND author='Yashwant Kanetkar';

    EXPLAIN ANALYZE
    SELECT * FROM books
    WHERE subject='C Programming' AND author='Yashwant Kanetkar';
    ```
    ```SQL
    CREATE INDEX idx_emp_dept_job ON emp(deptno, job);

    SELECT * FROM emp WHERE deptno=20 AND job='CLERK';
    ```
* Unique Index
    * Ensures that value is not duplicated.
    
    ```SQL
    DROP INDEX idx_books_name ON books;

    CREATE UNIQUE INDEX idx_books_name_uni ON books(name);
    -- will create index only if no records are duplicated.
    -- otherwise raise error (in our case -- error -- Duplicate entry 'ANSI C Programming')

    CREATE UNIQUE INDEX idx_books_idname ON books(id, name);
    -- will create index only if no combination (id & name) is duplicated.

    SELECT * FROM books
    WHERE id=1001 AND name='ANSI C Programming';
    ```
* Limitations of Indexes
    - CREATE INDEX will take significant time if too many records in the table.
    - Creating index will occupy some space on server disk.
    - Indexes are updated on each DML operation. It will slow down DML execution.
    - Creating indexes on externally stored columns (like TEXT or BLOB) is limited (not full support in MySQL). Also they may be slower. In MySQL you can create index on first 10 chars/bytes of TEXT/BLOB.
        ```SQL
        CREATE TABLE test1(c1 CHAR(10), c2 VARCHAR(10), c3 TEXT(10));
        -- ...
        CREATE INDEX idx1 ON test1(c1); -- okay (efficient)
        CREATE INDEX idx2 ON test1(c3); -- may be error
        CREATE INDEX idx2 ON test1(c3(10)); -- okay
        ```
* When PK, FK, and UNIQUE constraints are applied on table; they internally create indexes.

### MongoDb
* Mongo is NoSQL database (not a RDBMS i.e. not using SQL language).
* Mongo concepts can be mapped to RDBMS:
    - Database  ->  Database
    - Table     ->  Collection
    - Row       ->  Document
    - Columns   ->  Fields
    - Primary key -> _id field
* Mongo docs are stored in Binary JSON format (BSON).
* Mongo records are JSON data:
    ```JS
    {
        "name": "Nilesh G",
        "age": 42,
        "canVote": true,
        "rating": 4.5,
        "hobbies": [ "Reading", "Programming" ]
        "contact": {
                "email": "nilesh@gmail.com",
                "mobile": "9876543210"
            },
        "academics": [
            { "std": "10th", "year": 1998 },
            { "std": "12th", "year": 2000 },
            { "std": "B.Sc.", "year": 2004 },
            { "std": "M.Sc.", "year": 2008 }
        ]
    }
    ```
* MongoDb have flexible schema (unlike RDBMS).

#### Mongo Installation
* Download Mongo Community edition from official website and install.
* It installs
    * Mongo server -- mongod.exe (listens port 27017) -- runs in background (no ui).
    * Mongo clients
        -- Mongo Compass -- gui client (installed by default in modern mongo).
        -- Mongo Shell -- cli client (need to install separately in modern mongo).
            - Follows JS syntax.

#### Mongo Commands
* cmd> mongosh

```JS
show databases

use classwork

db

show collections
```
* db.colname.insertOne({new json doc})
* db.colname.insertMany([ {new json doc1}, {new json doc2}, ... ])
```
db.people.insertOne({name: "Nilesh", addr: "Pune", age: 42})

db.people.insertOne({name: "Steve", addr: "LA", age: 57})

show collections

show dbs

db.people.insertMany([
    { name: "Batman", addr: "Gotham" },
    { name: "Superman", addr: "Crypton", powers: ["Fly", "X-ray"] },
    { name: "Black Panther", addr: "Wakhanda", email: "panther@gmail.com" }
])
```
```JS

db.dept.insertMany([
    {_id:10,dname:"ACCOUNTING",loc:"NEW YORK"},
    {_id:20,dname:"RESEARCH",loc:"DALLAS"},
    {_id:30,dname:"SALES",loc:"CHICAGO"},
    {_id:40,dname:"OPERATIONS",loc:"BOSTON"}
]);

db.emp.insertOne({_id:7369,ename:"SMITH",job:"CLERK",mgr:7902,sal:800.00,deptno:20});
db.emp.insertOne({_id:7499,ename:"ALLEN",job:"SALESMAN",mgr:7698,sal:1600.00,comm:300.00,deptno:30});
db.emp.insertOne({_id:7521,ename:"WARD",job:"SALESMAN",mgr:7698,sal:1250.00,comm:500.00,deptno:30});
db.emp.insertOne({_id:7566,ename:"JONES",job:"MANAGER",mgr:7839,sal:2975.00,deptno:20});
db.emp.insertOne({_id:7654,ename:"MARTIN",job:"SALESMAN",mgr:7698,sal:1250.00,comm:1400.00,deptno:30});
db.emp.insertOne({_id:7698,ename:"BLAKE",job:"MANAGER",mgr:7839,sal:2850.00,deptno:30});
db.emp.insertOne({_id:7782,ename:"CLARK",job:"MANAGER",mgr:7839,sal:2450.00,deptno:10});
db.emp.insertOne({_id:7788,ename:"SCOTT",job:"ANALYST",mgr:7566,sal:3000.00,deptno:20});
db.emp.insertOne({_id:7839,ename:"KING",job:"PRESIDENT",sal:5000.00,deptno:10});
db.emp.insertOne({_id:7844,ename:"TURNER",job:"SALESMAN",mgr:7698,sal:1500.00,comm:0.00,deptno:30});
db.emp.insertOne({_id:7876,ename:"ADAMS",job:"CLERK",mgr:7788,sal:1100.00,deptno:20});
db.emp.insertOne({_id:7900,ename:"JAMES",job:"CLERK",mgr:7698,sal:950.00,deptno:30});
db.emp.insertOne({_id:7902,ename:"FORD",job:"ANALYST",mgr:7566,sal:3000.00,deptno:20});
db.emp.insertOne({_id:7934,ename:"MILLER",job:"CLERK",mgr:7782,sal:1300.00,deptno:10});
```
* _id is unique identity of each document (record).
    - If _id not given in insert operation, a new id is auto-generated by mongo client.
    - This auto-generated id is of 12 bytes and guranteed to be unique.
    - If _id given in insert operation, it will be used to uniquely identify the document. Duplicate _id is not allowed - will cause error.

* db.colname.find(criteria, projection) -> mongo cursor
* db.colname.findOne(criteria, projection) -> doc object
```JS
db.people.find()

db.people.findOne()
```

* Mongo cursor functions
    - sort() - returns cursor
    - limit() - returns cursor
    - skip() - returns cursor
    - pretty() - default nowadays (void)
    - count() - returns integer

```JS
db.emp.find().count()

db.emp.find().pretty()

// sort emps by sal in desc order
// SELECT * FROM emp ORDER BY sal DESC
db.emp.find().sort({ sal: -1 })

// sort emps by deptno and job in asc order
// SELECT * FROM emp ORDER BY deptno ASC, job ASC
db.emp.find().sort({ deptno: 1, job: 1 })

// find emp with highest sal
// SELECT * FROM emp ORDER BY sal DESC LIMIT 1
db.emp.find().sort({ sal: -1 }).limit(1)

// find emp with third lowest sal
// SELECT * FROM emp ORDER BY sal ASC LIMIT 2, 1
db.emp.find().sort({ sal: 1 }).skip(2).limit(1)
```

* db.colname.find( {}, { projection })
    * projection: colname: 1/0, colname: true/false
    * when no criteria { empty }: all records fetched

```JS
db.emp.find({}, {_id: 1, ename: 1, sal: 1})
// inclusion projection (what to show?)

db.emp.find({}, {_id: 0, job: 0, hire: 0, comm: 0, mgr: 0})
// exclusion projection (what not to show?)

db.emp.find({}, {job: 1, sal: 0, ename: 1, comm: 0})
// ERROR: Cannot do exclusion on field sal in inclusion projection

db.emp.find({}, {ename: 1, job: 1})
// _id is shown by default

db.emp.find({}, {ename: 1, job: 1, _id: 0})
// do not show _id, show ename & job
// inclusion projection should not contain exclusion fields. but _id is exception.
```
* db.colname.find({criteria})
    - condition can be given
        - using comparison operators: $eq (default), $ne, $gt, $lt, $gte, $lte
        - using logical operators: $and, $or, $nor
        - using misc operators: $in, $nin, $exist, ...

```JS
// SELECT * FROM emp WHRER ename='KING';
db.emp.find({ ename: 'KING' })

// SELECT * FROM emp WHRER deptno=10;
db.emp.find({ deptno: 10 })

// SELECT * FROM emp WHERE sal > 2500;
db.emp.find({
    sal: { $gt: 2500.0 }
})

// SELECT * FROM emp WHERE sal < 2500 AND sal > 2000;
db.emp.find({
    sal: {
        $lt: 2500,
        $gt: 2000
    }
})

// SELECT * FROM emp WHERE deptno != 30;
db.emp.find({
    deptno: { $ne: 30 }
})

// SELECT * FROM emp WHERE job IN ('ANALYST', 'PRESIDENT', 'MANAGER');
db.emp.find({
    job: { $in: [ 'ANALYST', 'PRESIDENT', 'MANAGER' ] }
})

// SELECT * FROM emp WHERE deptno = 20 AND job = 'MANAGER';
db.emp.find({
    deptno: 20,
    job: 'MANAGER'
})

db.emp.find({
    $and: [
        { deptno: 20 },
        { job: 'MANAGER' }
    ]
})

// SELECT * FROM emp WHERE deptno = 10 OR job = 'ANALYST';
db.emp.find({
    $or: [
        { deptno: 10 },
        { job: 'ANALYST' }
    ]
})

// SELECT * FROM emp WHERE sal < 1000 OR sal > 3000;
db.emp.find({
    $or: [
        { sal: { $lt: 1000 } },
        { sal: { $gt: 3000 } }
    ]
})

// SELECT * FROM emp WHERE ename = 'king';
db.emp.find({
    ename: 'king'
});
// no records found -- case sensitive search

// to search with patterns use regex syntax /pattern/
db.emp.find({
    ename: /king/i
})
// regex option "i" makes search case in-sensitive

// create regex patterns using wild-card chars
//  ^ -- match at the start
//  $ -- match at the end
//  [a-z] -- match any char in range a-z
//  {}, ., +, ?, ...

// SELECT * FROM emp WHERE ename LIKE 'M%'
db.emp.find({
    ename: /^M/
})

// SELECT * FROM emp WHERE ename LIKE '%ER'
db.emp.find({
    ename: /ER$/
})

// SELECT * FROM emp WHERE ename LIKE '%U%'
db.emp.find({
    ename: /U/
})

// find emp whose name contains 4 alphabets
db.emp.find({
    ename: /^[A-Z][A-Z][A-Z][A-Z]$/
})

// find emps that have comm field.
db.emp.find({
    comm: { $exists: true }
})

// display name, job, sal, deptno of CLERK with 2nd highest sal.
// SELECT ename, job, sal, deptno FROM emp WHERE job = 'CLERK' ORDER BY sal DESC LIMIT 1, 1
db.emp.find({
    job: 'CLERK'
}, {
    ename: 1, job: 1, sal: 1, deptno: 1, _id: 0
}).sort({
    sal: -1
}).skip(1).limit(1)
```

* db.colname.updateOne(criteria, changes, options)
* db.colname.updateMany(criteria, changes, options)
* changes: $set, $inc, $mul, ...

```JS
// increment age of Nilesh by 1.
db.people.updateOne({
    name: 'Nilesh'
}, {
    $inc: {
        age: 1
    }
})

// decrement age of Nilesh by 1.
db.people.updateOne({
    name: 'Nilesh'
}, {
    $inc: {
        age: -1
    }
})

// set addr of Nilesh to Mumbai, canVote field to true.
db.people.updateOne({
    name: 'Nilesh'
}, {
    $set: {
        addr: 'Mumbai',
        canVote: true
    }
})

db.people.findOne({
    name: 'Nilesh'
})

// increase sal of all emps by 10%.
db.emp.updateMany({ }, {
    $mul: {
        sal: 1.1
    }
})

```

```JS
// change addr of James Bond with age 60 to London. Also set his company to MI6.
db.people.updateOne({
    name: 'James Bond',
    age: 60
}, {
    $set: {
        addr: 'London',
        company: 'MI6'
    }
})
// no record found, so no record updated

db.people.updateOne({
    name: 'James Bond',
    age: 60
}, {
    $set: {
        addr: 'London',
        company: 'MI6'
    }
}, {
    upsert: true
})

db.people.findOne({
    name: 'James Bond'
})

```
* db.colname.deleteOne({criteria})
* db.colname.deleteMany({criteria})
```JS
// DELETE FROM people WHERE name = 'Nilesh';
db.people.deleteOne({
    name: 'Nilesh'
})

// DELETE FROM people WHERE age > 50;
db.people.deleteMany({
    age: { $gt : 50 }
})

// DELETE FROM people;
db.people.deleteMany({})

show collections

db.people.drop()

show collections
```

```JS
db.dropDatabase("classwork")
```

### NoSQL **
