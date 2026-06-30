# Database Technologies

### Mongo Db
* **MongoDB** is a **NoSQL document-oriented database**.
* Stores data in **BSON (Binary JSON)**
* Schema-less (flexible structure)
* High performance
* Horizontal scalability
* Supports indexing, replication, sharding

#### Mongo Indexes
* Faster searching
* Types of indexes: Simple index, Composite index, Unique index, TTL index, Geospatial index
* Syntax: db.colname.createIndex({field1: 1/-1, ...}, {options})
* Simple Index
    ```JS
    db.emp.createIndex({mgr: 1})

    db.emp.find({mgr: 7839})
    // search by mgr will be faster
    ```
* Composite Index
    ```JS
    db.emp.createIndex({deptno: 1, job: 1})

    db.emp.find({
        deptno: 20,
        job: "CLERK"
    })
    // search by deptno & job will be faster
    ```
* Unique Index
    ```JS
    db.emp.createIndex({ename: 1}, {unique: true})

    db.emp.find({ename: "KING"})
    // search by ename will be faster
    // duplicate ename not allowed
    ```
* By default each mongo collection is indexed on "_id" field. It is unique index.
* Index operations
    ```JS
    db.emp.getIndexes()
    // show list of indexes

    db.emp.dropIndex({mgr: 1})
    // drop index on mgr field    
    ```

#### Mongo Aggregation Pipeline
* Enables advanced mongo query features like grouping, joins, sorting, projection, filtering, ...
* Syntax: db.colname.aggregate([
    { stage1 },
    { stage2 },
    { stage3 },
    ...
])

```JS
// display total sal and max sal for each job is desc order of total sal if total sal > 5000.
// SELECT job, SUM(sal), MAX(sal) FROM emp GROUP BY job HAVING SUM(sal) > 5000 ORDER BY SUM(sal) DESC;

db.emp.aggregate([
{
    $group: {
        _id: "$job",
        total: { $sum : "$sal" },
        maxsal: { $max : "$sal" }
    }
},
{
    $match: {
        total: { $gt : 5000 }
    }
},
{
    $sort: {
        total: -1
    }
}
])


```

### NoSQL

#### Core Concept
**NoSQL = "Not Only SQL"**
* Non-relational database systems
* Designed for:
  * Large-scale data
  * Distributed systems
  * High availability
  * Flexible schema
* Handles **structured, semi-structured, and unstructured data**
  * structured data -- fixed columns (like RDBMS)
  * unstructured data -- text, images, videos, audios
  * semi-structured data -- flexible schema (evolving structure)
      * e.g. XML, JSON data
* Schema-less or dynamic schema
* Optimized for **horizontal scaling**
* Used heavily in Big Data, real-time web apps, IoT, social media platforms.
* Examples: MongoDB, Cassandra, Redis, Neo4j, ...

#### Brief History
* Timeline
    * 1970: Relational databases (SQL) dominate
    * 2000s: Internet boom → massive data growth
    * 2004: Google Big-table introduced
    * 2007–2009: Term **NoSQL** popularized
    * 2009: Global conference - `#nosql` trending on twitter
    * 2009+: Rapid adoption in web-scale companies
* Drivers (Why):
    * Need for distributed systems
    * Handling unstructured data
    * High write/read throughput

#### Vertical vs Horizontal Scalability

##### Vertical Scaling (Scale Up)
* Add more CPU/RAM to same machine
* Used by traditional RDBMS
* Limited by hardware capacity
* Expensive

##### Horizontal Scaling (Scale Out)
* Add more machines (nodes)
* Data distributed across nodes
* Used by NoSQL
* Cost-effective
* High fault tolerance
* NoSQL is built primarily for **horizontal scaling**.

#### CAP Theorem
* Proposed by: Eric Brewer
* A distributed system can guarantee only **2 out of 3**:

| Property                    | Meaning                               |
| --------------------------- | ------------------------------------- |
| **C** – Consistency         | All nodes see same data at same time  |
| **A** – Availability        | Every request gets a response         |
| **P** – Partition Tolerance | System works despite network failures |

##### Possible Combinations:
* **CP** (Consistency + Partition tolerance)
* **AP** (Availability + Partition tolerance)
* In distributed systems, **P is mandatory**, so choose between C and A.

#### BASE Principle (Used in NoSQL)

* Opposite of ACID (used in RDBMS)

| BASE                         | Meaning                                |
| ---------------------------- | -------------------------------------- |
| **BA** – Basically Available | System guarantees availability         |
| **S** – Soft State           | State may change over time             |
| **E** – Eventual Consistency | Data will become consistent eventually |

* NoSQL favors **availability and scalability over strict consistency**

#### Types of NoSQL Databases

##### Key-Value Stores
* Data stored as key → value pairs
    - Key usually string (or binary)
    - Value of any type any length
* Huge distributed hash-table
* Fast lookups (search by key)
* Sample data:
    - "AC/1/Name" -> "Stud1 Name"
    - "AC/1/Address" -> "Pune, ..."
    - "AC/1/Photo" -> Binary Photo
    - "AC/2/Name" -> "Stud2 Name"
    - "AC/2/Address" -> "Mumbai, ..."
* Example: Redis, Amazon DynamoDB
* Use cases: caching, sessions, real-time recommendations

##### Document Stores
* Store data in JSON/BSON format
* Flexible schema
* Sample Data:
    - { "name": "Superman", "addr": "Crypton" }
    - { "name": "James Bond", "addr": "London", "age": 60 }
* Example: MongoDB, CouchDB
* Use cases: content management, e-commerce apps

##### Column-Family (Wide Column) Stores
* Data stored in columns instead of rows
* Highly scalable
* Sample Schema:
    * People --> Name, Info
        * Name family sub columns --> FirstName, LastName, MidName, ...
        * Info family sub columns --> Address, Age, Company, Email, ...
    * Under column family, subcolumns can be added dynamically.
* Sample Data:
    * Name -->
        - (id=1) FirstName=James, LastName=Bond
        - (id=2) FirstName=Superman
        - ...
    * Info -->
        - (id=1) Addr=London, Age=60
        - (id=2) Addr=Crypton
        - ...
* Example: Cassandra, HBase
* Use cases: analytics, time-series data

##### Graph Databases
* Data stored as nodes and relationships
* Optimized for relationship queries
* Sample Data:
    * depts (nodes) -- D10, D20, D30
    * emps (nodes) --> E_KING, E_BLAKE, E_MARTIN, E_SCOTT, ...
    * Relations:
        * E_KING, E_MARTIN -- works in --> D10
        * E_BLAKE -- works in --> D30
        * E_SCOTT -- works in --> D20
* Example: Neo4j
* Use cases: social networks, fraud detection, recommendation engines

#### NoSQL vs SQL (RDBMS)
| Feature      | SQL (RDBMS)     | NoSQL                        |
| ------------ | --------------- | ---------------------------- |
| Schema       | Fixed           | Dynamic                      |
| Scaling      | Vertical        | Horizontal                   |
| Joins        | Supported       | Limited/No joins             |
| Transactions | ACID            | BASE                         |
| Best for     | Structured data | Large-scale distributed data |

#### Sharding
* Horizontal partitioning of data
* Data split across multiple servers
* Improves:
  * Performance
  * Scalability
  * Availability

#### Replication
* Copies of data stored on multiple nodes
* Ensures:
  * Fault tolerance
  * High availability
* Types:
    * Master-Slave
    * Peer-to-Peer

#### NoSQL use cases
* When to Use NoSQL?
    * Large data volume
    * Rapid development
    * Flexible schema
    * Real-time analytics
    * Distributed systems
* Not ideal when:
    * Complex joins required
    * Strong ACID transactions mandatory (banking systems)

#### Advantages
* High scalability
* Flexible schema
* High performance
* Cost-effective
* Handles big data

#### Disadvantages
* Limited/No standardization
* Complex queries harder
* Eventual consistency issues
* Not ideal for complex transactions

### MySQL DCL - Data Control Language
* Security is built-in in RDBMS.
    * Authentication -- User login with username & password.
    * PRIVILEGES (i.e. Permissions) -- Authorization
* User creation (by root user)
    ```SQL
    CREATE DATABASE trainreservation;

    CREATE USER 'mgr'@'%' IDENTIFIED BY 'mgr@123';
    -- '%' --> 'mgr' can login from any machine in network
    -- 'localhost' --> 'mgr' can login from server machine
    -- 'ip-addr' -- 'mgr' can login from machine with given ip

    GRANT ALL ON trainreservation.* TO 'mgr'@'%' WITH GRANT OPTION;
    -- full permissions on all objects inside trainreservation db

    FLUSH PRIVILEGES;
    -- activate the permissions

    EXIT;
    ```
* Users & Permissions are stored in system databases/tables.
    ```SQL
    -- can try these commands with "root" login
    SHOW DATABASES;

    USE mysql;

    SHOW TABLES;
    -- system tables

    DESCRIBE user;

    SELECT user, host FROM user;

    SHOW GRANTS FOR mgr@'%';
    ```
* DROP USER
    ```SQL
    -- with root login
    DROP USER username@'machine';
    ```

* PRIVILEGES
    * Two types -- System Privileges and Object Privileges
    * System Privileges -- only for admin level users (root)
        * CREATE USER, CREATE DATABASE, CREATE TRIGGER, ...
    * Object Privileges -- for general users
        * Table level, Procedure level, ...
        * SELECT, INSERT, UPDATE, DELETE, CALL, ...

* Security Example:
    * dba(root) --> mgr --> teamlead --> dev1 & dev2
    ```SQL
    -- with root login
    CREATE USER teamlead@'%' IDENTIFIED BY 'teamlead@123';

    CREATE USER dev1@'%' IDENTIFIED BY 'dev1@123';

    CREATE USER dev2@'%' IDENTIFIED BY 'dev2@123';
    ```

    ```SQL
    -- with mgr login
    USE trainreservation;

    CREATE TABLE trains (id INT, name VARCHAR(100));

    GRANT INSERT, UPDATE, SELECT ON trainreservation.* TO teamlead@'%' WITH GRANT OPTION;

    GRANT CREATE ON trainreservation.* TO teamlead@'%';
    ```

    ```SQL
    -- with teamlead login
    SHOW GRANTS;

    USE trainreservation;

    CREATE TABLE passengers (id INT, name VARCHAR(40));
    INSERT INTO passengers VALUES (1, 'P1'), (2, 'P2');

    DELETE FROM passengers WHERE id=2; -- error

    GRANT INSERT, SELECT ON trainreservation.passengers TO dev1@'%';

    GRANT SELECT ON trainreservation.passengers TO dev2@'%';

    ```
    ```SQL
    -- with dev1 login
    USE trainreservation;

    SHOW TABLES;

    SHOW GRANTS;

    INSERT INTO passengers VALUES (3, 'P3');

    SELECT * FROM passengers; 
    ```
    ```SQL
    -- with dev2 login
    USE trainreservation;

    SHOW TABLES;

    SHOW GRANTS;

    INSERT INTO passengers VALUES (4, 'P4'); -- error

    SELECT * FROM passengers; 
    ```

* root user can create another admin login and give full permissions
    ```SQL
    -- with root lodin
    CREATE USER admin@'%' IDENTIFIED BY 'admin@123';

    GRANT ALL ON *.* TO admin@'%';

    -- now admin can perform all ops on db.

    REVOKE ALL ON *.* FROM admin@'%';
    ```

### Codd's Rules

**Codd’s Rules** were defined by Edgar F. Codd to explain what a *true relational database* should follow

0. Foundation Rule -- **Must be fully relational**
   If a system says it’s relational, it must manage data using relational concepts only (tables).

1. **Data stored only in tables**
   Everything is stored in rows and columns — nothing else.

2. **Each value is easy to find**
   You can find any data using: **Table name + Primary Key + Column name**.

3. **Supports NULL properly**
   The database must handle missing or unknown values correctly.

4. **Metadata stored like normal data**
   Information about tables (structure) is also stored in tables.

5. **At least one standard query language**
   There must be a proper language (like SQL) to work with data.

6. **Updatable views**
   If a view can logically be updated, the system should allow it.

7. **Set-level operations**
   Insert, update, and delete should work on multiple rows at once (not just one by one).

8. **Physical data independence**
   Changes in storage (like file structure) should not affect programs.

9. **Logical data independence**
   Changes in table structure should not break applications (if logically possible).

10. **Integrity rules inside the database**
    Constraints (like primary/foreign keys) must be stored in the database, not in application code.

11. **Distribution transparency**
    Users shouldn’t know or care if data is stored in multiple locations.

12. **No bypassing rules**
    Low-level access should not be able to break constraints or rules.

### Window Functions
* https://www.mysqltutorial.org/mysql-window-functions/
* Window functions allows you to process data in subsets (part of data).
* Similar operations can be performed using GROUP BY. However, due to GROUP BY you loose access to individual columns.
    ```SQL
    SELECT deptno, SUM(sal) FROM emp GROUP BY deptno;
    -- now you cannot access ename comm, job of each emp (in same query).
    ```
* Window function allow to perform such operations in groups/partitions, without loosing access to other columns.
* Window Functions -- Two types
    - Aggregate fns - SUM(), AVG(), MIN(), MAX(), COUNT(), ...
    - Non-aggregate fns - RANK(), DENSE_RANK(), ROW_NUMBER(), LEAD(), LAG(), FIRST_VALUE(), ...
* Syntax: fn() OVER (window spec)
    - window spec can be
        - PARTITION BY colname
        - ORDER BY colname ASC|DESC
        - or combination of PARTITION BY & ORDER BY
* Examples:

```SQL
SELECT SUM(sal) FROM emp;

SELECT ename, SUM(sal) FROM emp; -- error

SELECT ename, SUM(sal) OVER() FROM emp;
-- () - no spec - all rows

SELECT deptno, SUM(sal) FROM emp GROUP BY deptno;

SELECT ename, deptno, SUM(sal) FROM emp GROUP BY deptno; -- error

SELECT ename, deptno, SUM(sal) OVER(PARTITION BY deptno) FROM emp;
```

```SQL
SELECT ename, ROW_NUMBER() OVER() sr, RANK() OVER() rnk, DENSE_RANK() OVER() drnk FROM emp;

SELECT ename, sal, ROW_NUMBER() OVER(ORDER BY sal DESC) sr, RANK() OVER(ORDER BY sal DESC) rnk, DENSE_RANK() OVER(ORDER BY sal DESC) drnk FROM emp;
```

```SQL
SELECT ename, deptno, sal, ROW_NUMBER() OVER(PARTITION BY deptno ORDER BY sal DESC) sr, RANK() OVER(PARTITION BY deptno ORDER BY sal DESC) rnk, DENSE_RANK() OVER(PARTITION BY deptno ORDER BY sal DESC) drnk FROM emp;
```

```SQL
-- find emps with highest sal in each dept.
WITH cte AS (
    SELECT ename, deptno, sal, ROW_NUMBER() OVER(PARTITION BY deptno ORDER BY sal DESC) sr, RANK() OVER(PARTITION BY deptno ORDER BY sal DESC) rnk, DENSE_RANK() OVER(PARTITION BY deptno ORDER BY sal DESC) drnk FROM emp
)
SELECT * FROM cte WHERE drnk = 1;
```

```SQL
-- find emps with 3rd highest sal
WITH cte AS (
    SELECT ename, deptno, sal, ROW_NUMBER() OVER(ORDER BY sal DESC) sr, RANK() OVER(ORDER BY sal DESC) rnk, DENSE_RANK() OVER(ORDER BY sal DESC) drnk FROM emp
)
SELECT * FROM cte WHERE drnk = 3;
```

```SQL
SELECT ename, deptno, sal, SUM(sal) OVER (ORDER BY sal) total FROM emp;

SELECT ename, deptno, sal, SUM(sal) OVER (PARTITION BY deptno ORDER BY sal) total FROM emp;

SELECT ename, deptno, sal, SUM(sal) OVER (PARTITION BY deptno ORDER BY sal) total FROM emp
WHERE deptno = 20;
```
