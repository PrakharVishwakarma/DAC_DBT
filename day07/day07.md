# Database Technologies

### Q & A

```SQL
CREATE VIEW v1 AS
SELECT empno, ename, sal, sal * 0.5 da FROM emp; 

SELECT * FROM v1;

INSERT INTO v1 VALUES(999, 'Test', 1000, 500);
-- error

UPDATE v1 SET da = sal * 0.5 WHERE empno = 7900;
-- error

INSERT INTO v1(empno, ename, sal) VALUES(1000, 'Donald', 2000);
-- error in MySQL
-- supported in Oracle, MS-SQL using INSTEAD OF triggers.

UPDATE v1 SET sal = 600.0 WHERE empno = 1000;
-- allowed in MySQL
```


### Stored Procedures

* Multiply SP

```SQL
DELIMITER $$

CREATE PROCEDURE sp_multiply(p_n1 INT, p_n2 INT)
BEGIN
    DECLARE v_result INT;
    SELECT p_n1 * p_n2 INTO v_result;
    INSERT INTO results VALUES (v_result, 'Multiply');
END;
$$

DELIMITER ;
```

```SQL
TRUNCATE results;

CALL sp_multiply(22, 6);

SELECT * FROM results;
```

* Divide SP -- Return Quotient & Remainder via out param
    - By default all SP params are in-params

```SQL
DELIMITER $$

CREATE PROCEDURE sp_divide(IN p_n1 INT, IN p_n2 INT, OUT p_quo INT, OUT p_rem INT)
BEGIN
    SET p_quo = p_n1 DIV p_n2;
    SET p_rem = p_n1 MOD p_n2;
END;
$$

DELIMITER ;
```

```SQL
CALL sp_divide(22, 7, @q, @r);
-- @q, @r are session variables (created in MySQL CLI)
-- auto destroyed when session "exit".

SELECT @q AS quotient, @r AS remainder;
```

* Calculate square of given number

```SQL
DELIMITER $$

CREATE PROCEDURE sp_square(INOUT p_num INT)
BEGIN
    SET p_num = p_num * p_num;
END;
$$

DELIMITER ;
```

```SQL
SET @num = 6;

CALL sp_square(@num);

SELECT @num;
```

* IN param
    * Input to SP.
    * Initialized by the caller.
    * Cannot be updated in SP.
    * Default - IN keyword is optional.
* OUT param
    * Output from SP.
    * Must be Initialized by the SP.
* INOUT param
    * Input to SP + Output from SP.
    * Must be Initialized by the caller.
    * May be overwritten/reassigned by SP.

* Write SP that takes empno as arg and display his name, sal and category (POOR, RICH, MIDDLE).

```SQL
DELIMITER $$

CREATE PROCEDURE sp_categorize_emp1(p_empno INT)
BEGIN
    DECLARE v_name VARCHAR(40);
    DECLARE v_sal DOUBLE;
    DECLARE v_category VARCHAR(40);
    SELECT ename, sal INTO v_name, v_sal FROM emp WHERE empno = p_empno;
    IF v_sal < 1500 THEN
        SET v_category = 'POOR';
    ELSEIF v_sal > 2500 THEN
        SET v_category = 'RICH';
    ELSE
        SET v_category = 'MIDDLE';
    END IF;
    SELECT v_name AS EmpName, v_sal AS EmpSalary, v_category AS EmpCategory;
END;
$$

DELIMITER ;
```

```SQL
CALL sp_categorize_emp1(7900);
```

* Write SP that takes empno as arg and display his name, sal and category (POOR, RICH, MIDDLE). Use CASE-WHEN statment.

```SQL
DROP PROCEDURE IF EXISTS sp_categorize_emp2;

DELIMITER $$

CREATE PROCEDURE sp_categorize_emp2(p_empno INT)
BEGIN
    DECLARE v_name VARCHAR(40);
    DECLARE v_sal DOUBLE;
    DECLARE v_category VARCHAR(40);
    SELECT ename, sal INTO v_name, v_sal FROM emp WHERE empno = p_empno;
    CASE
        WHEN v_sal < 1500 THEN
            SET v_category = 'POOR';
        WHEN v_sal > 2500 THEN
            SET v_category = 'RICH';
        ELSE
            SET v_category = 'MIDDLE';
    END CASE;
    SELECT v_name AS EmpName, v_sal AS EmpSalary, v_category AS EmpCategory;
END;
$$

DELIMITER ;
```

```SQL
CALL sp_categorize_emp2(7900);
```

* Write 1-5 in results table using WHILE loop and 6-10 in results table using REPEAT loop.

```SQL
DELIMITER $$

CREATE PROCEDURE sp_loops()
BEGIN
    DECLARE v_i INT DEFAULT 1;
    DECLARE v_j INT DEFAULT 6;

    WHILE v_i <= 5 DO
        INSERT INTO results VALUES (v_i, 'While Loop');
        SET v_i = v_i + 1;
    END WHILE;

    REPEAT
        INSERT INTO results VALUES (v_j, 'Repeat Loop');
        SET v_j = v_j + 1;
    UNTIL v_j > 10
    END REPEAT;
END;
$$

DELIMITER ;
```

```SQL
TRUNCATE results;

CALL sp_loops();

SELECT * FROM results;
```

* Show all procedures / Show procedure code.

```SQL
SHOW PROCEDURE STATUS LIKE 'sp_%';

SHOW PROCEDURE STATUS LIKE 'sp_loops';

SHOW CREATE PROCEDURE sp_loops;
```

* How to use LEAVE with WHILE loop?

```SQL
DELIMITER $$

CREATE PROCEDURE sp_leavewhile(p_num INT)
BEGIN
    DECLARE v_i INT DEFAULT 1;
    DECLARE v_res INT;
    calc_table: WHILE 1 DO
        SET v_res = p_num * v_i;
        INSERT INTO results VALUES (v_res, CONCAT(p_num, ' * ', v_i));
        SET v_i = v_i + 1;
        IF v_i > 10 THEN
            LEAVE calc_table;
        END IF;
    END WHILE;
END;
$$

DELIMITER ;
```

```SQL
TRUNCATE results;

CALL sp_leavewhile(27);

SELECT * FROM results;
```

### Exception Handling
* Exception -- Runtime problems/errors.
    ```SQL
    DROP TABLE random_name;
    -- ERROR 1051 (42S02): Unknown table 'classwork.random_name'

    INSERT INTO dept VALUES (10, 'ACC', 'MARS');
    -- ERROR 1062 (23000): Duplicate entry '10' for key 'dept.PRIMARY'
    ```
* Exception Handling -- Take action upon error.
* When error occurs, handler will be executed (if implemented).
* Exception handler types/actions
    - EXIT handler: after execution of handler, the program stops. Next line not executed.
    - CONTINUE handler: after execution of handler, the next line after the error is executed.
* Two ways to implement exception handler
    - Single Liner
    - Multi Liner PSM block --> BEGIN ... END
* Handler syntax
    ```SQL
    DECLARE action HANDLER FOR condition handler_implementation;
    -- action = EXIT or CONTINUE
    -- condition = Error code or Error alias
        -- https://dev.mysql.com/doc/mysql-errors/8.0/en/server-error-reference.html
    -- handler_implementation = Single liner or BEGIN ... END
    ```
* Example 1: EXIT handler
    ```SQL
    DELIMITER $$

    CREATE PROCEDURE sp_add_dept1(p_deptno INT, p_dname VARCHAR(40), p_loc VARCHAR(40))
    BEGIN
        DECLARE EXIT HANDLER FOR 1062
        BEGIN
            SELECT 'Dept Add Failed' AS msg; 
        END;
        INSERT INTO dept VALUES (p_deptno, p_dname, p_loc);
        SELECT 'Dept Added Successfully' AS msg;
    END;
    $$

    DELIMITER ;
    ```

    ```SQL
    SELECT * FROM dept; -- 10, 20, 30 present

    CALL sp_add_dept1(40, 'OPERATIONS', 'BOSTON'); -- okay (success msg)

    CALL sp_add_dept1(10, 'ACC', 'MARS'); -- error: primary key (failure msg)
    ```
* Example 2: CONTINE handler
    ```SQL
    DELIMITER $$

    CREATE PROCEDURE sp_add_dept2(p_deptno INT, p_dname VARCHAR(30), p_loc VARCHAR(30))
    BEGIN
        DECLARE v_err INT DEFAULT 0;
        DECLARE CONTINUE HANDLER FOR 1062 SET v_err = 1;
        INSERT INTO dept VALUES (p_deptno, p_dname, p_loc);
        IF v_err = 1 THEN
            SELECT 'Dept Add Failed' AS msg;
        ELSE
            SELECT 'Dept Add Success' AS msg;
        END IF;
    END;
    $$

    DELIMITER ;
    ```

    ```SQL
    CALL sp_add_dept2(50, 'TRAINING', 'PUNE');

    CALL sp_add_dept2(50, 'TRAINING', 'MUMBAI'); -- error
    ```
* Example 3: Error Alias
    ```SQL
    DELIMITER $$

    CREATE PROCEDURE sp_add_dept3(p_deptno INT, p_dname VARCHAR(30), p_loc VARCHAR(30))
    BEGIN
        DECLARE v_err INT DEFAULT 0;
        DECLARE DUP_KEY_ERR CONDITION FOR 1062; -- Error Alias
        DECLARE CONTINUE HANDLER FOR DUP_KEY_ERR SET v_err = 1;
        INSERT INTO dept VALUES (p_deptno, p_dname, p_loc);
        IF v_err = 1 THEN
            SELECT 'Dept Add Failed' AS msg;
        ELSE
            SELECT 'Dept Add Success' AS msg;
        END IF;
    END;
    $$

    DELIMITER ;
    ```
    ```SQL
    CALL sp_add_dept3(50, 'TRAINING', 'MUMBAI'); -- error
    ```
* Example 4: Generic Exception Handler
    ```SQL
    DELIMITER $$

    CREATE PROCEDURE sp_add_dept4(p_deptno INT, p_dname VARCHAR(30), p_loc VARCHAR(30))
    BEGIN
        DECLARE v_err INT DEFAULT 0;
        DECLARE CONTINUE HANDLER FOR SQLEXCEPTION SET v_err = 1;
        INSERT INTO dept VALUES (p_deptno, p_dname, p_loc);
        IF v_err = 1 THEN
            SELECT 'Dept Add Failed' AS msg;
        ELSE
            SELECT 'Dept Add Success' AS msg;
        END IF;
    END;
    $$

    DELIMITER ;
    ```
    ```SQL
    CALL sp_add_dept4(50, 'TRAINING', 'MUMBAI'); -- error
    ```

* How to throw exception?
    ```SQL
    SIGNAL SQLSTATE '45000';
    ```

    - SIGNAL keyword is similar to C++ "throw" keyword. It raise the error.
    - Must throw some SQL state e.g. '45000' is user defined error state.
    
    ```SQL
    SIGNAL SQLSTATE '45000'
    SET MESSAGE_TEXT = 'User-defined Error Message'; -- custom error message
    ```

### Cursors
* Cursor is an object used to process the results of SELECT query row by row.
* Cursor can be used in MySQL programs (SP, Fn, or Triggers).
* Example 1: Read depts and add deptno, dname in lower case into results table -- using cursor.
    ```SQL
    DROP PROCEDURE IF EXISTS sp_get_depts;

    DELIMITER $$

    CREATE PROCEDURE sp_get_depts()
    BEGIN
        DECLARE v_err INT DEFAULT 0;
        DECLARE v_deptno INT;
        DECLARE v_dname VARCHAR(40);
        DECLARE v_cur CURSOR FOR SELECT deptno, dname FROM dept;
        DECLARE CONTINUE HANDLER FOR NOT FOUND SET v_err = 1;
        OPEN v_cur;
        process: LOOP
            FETCH v_cur INTO v_deptno, v_dname;
            IF v_err = 1 THEN
                LEAVE process;
            END IF;
            INSERT INTO results VALUES (v_deptno, LOWER(v_dname));
        END LOOP;
        CLOSE v_cur;
        SELECT 'Depts Fetched to results table.' AS msg;
    END;
    $$

    DELIMITER ;
    ```
    ```SQL
    TRUNCATE results;

    CALL sp_get_depts();

    SELECT * FROM results;
    ```
* Above example is too simple -- demonstarting cursor syntax only. Same requirement can be fulfilled using a single query.
    ```SQL
    TRUNCATE results;

    INSERT INTO results
    SELECT deptno, LOWER(dname) FROM dept;
    
    SELECT * FROM results;
    ```

* Example 2: Compare rows of t1 & t2 and write the max into results table with ascii value. 
    ```SQL
    SELECT * FROM t1; -- A, B, C, D
    SELECT * FROM t2; -- B, C, X, Y
    ```
    ```SQL
    DELIMITER $$

    CREATE PROCEDURE sp_cursor()
    BEGIN
        DECLARE v_err INT DEFAULT 0;
        DECLARE v1 CHAR(1);
        DECLARE v2 CHAR(1);
        DECLARE v_cur1 CURSOR FOR SELECT c1 FROM t1; -- cur1 for t1
        DECLARE v_cur2 CURSOR FOR SELECT c2 FROM t2; -- cur2 for t2
        DECLARE CONTINUE HANDLER FOR NOT FOUND SET v_err = 1;
        -- open cur1 and cur2
        OPEN v_cur1;
        OPEN v_cur2;
        findmax: LOOP
            -- get values into variables cur1 -> v1, cur2 -> v2
            FETCH v_cur1 INTO v1;
            IF v_err = 1 THEN
                LEAVE findmax;
            END IF;
            FETCH v_cur2 INTO v2;
            -- compare v1, v2 and write max into the results table
            IF v1 > v2 THEN
                INSERT INTO results VALUES (ASCII(v1), CONCAT('t1 Max - ', v1));
            ELSE
                INSERT INTO results VALUES (ASCII(v2), CONCAT('t2 Max - ', v2));
            END IF;
        END LOOP; -- repeat for all the rows
        -- close cur1 and cur2
        CLOSE v_cur2;
        CLOSE v_cur1;
    END;
    $$

    DELIMITER ;
    ```

    ```SQL
    TRUNCATE results;

    CALL sp_cursor();

    SELECT * FROM results;
    ```
* Cursor steps
    * step 1: declare cursor variable with SELECT query.
        > DECLARE v_cur CURSOR FOR SELECT ...;
    * step 2: declare end-of-cursor error handler -- NOT FOUND error.
        > DECLARE CONTINUE HANDLER FOR NOT FOUND SET v_err = 1;
    * step 3: open the cursor
        > OPEN v_cur;
    * step 4: fetch current row into the variables.
        > FETCH v_cur INTO var1, var2, ...;
    * step 5: if end of cursor (NOT FOUND error -> v_err set to 1), leave the loop; otherwise process the current row.
        - Repeat steps 4 & 5 for all the rows -- in LOOP.
    * step 6: close the cursor
        - CLOSE v_cur;
* MySQL Cursor characteristics:
    - Read-only -- can only read values using cursor (cannnot UPDATE them back in table).
    - Forward-only -- each FETCH will get the next row (cannot traverse in reverse direction).
    - Asensitive -- while processing the cursor row by row, if any record is updated externally (by some other client), then the modified record (changes) will be visible with cursor. 
* Cursor applications:
    - Process the rows one by one.
* How cursor works internally?
    - When cursor is "OPEN"ed, by default it is at 0th position (at beginning - no row fetched yet).
    - On first "FETCH" operation, first row of the SELECT query is fetched into the given variables and internally position is set to the next row.
    - On next "FETCH" the next row will be fetched into the variables and again position is set to the next row.
    - When cursor is "CLOSE"d, cannot use cursor further.

### Functions
* SP is MySQL Program, that does not return value explicitly (may return via output).
* Function is MySQL Program, that returns a value. The result of function may depend on its input args and/or other factors.
* MySQL already have set of built-in SQL functions.
* MySQL Functions only allow IN params.
* Here we can write user-defined SQL function.
* Syntax:
    ```SQL
    DELIMITER $$

    CREATE FUNCTION fn_name(p1 TYPE1, p2 TYPE2, ...)
    RETURNS RET_TYPE
    [NOT] DETERMINISTIC
    BEGIN
        -- fn body
        RETURN val;
    END;
    $$

    DELIMITER ;
    ```
    ```SQL
    SELECT fn_name(arg1, arg2, ...);
    -- OR
    SELECT cols, fn_name(arg1, arg2, ...) FROM tablename;
    ```
* Example 1: Addition of two numbers. Note: any arg can be null.
    ```SQL
    DELIMITER $$

    CREATE FUNCTION fn_add(p_n1 DOUBLE, p_n2 DOUBLE)
    RETURNS DOUBLE
    DETERMINISTIC
    BEGIN
        DECLARE v_num1 DOUBLE DEFAULT COALESCE(p_n1, 0.0);
        DECLARE v_num2 DOUBLE DEFAULT COALESCE(p_n2, 0.0);
        DECLARE v_result DOUBLE DEFAULT v_num1 + v_num2;
        RETURN v_result;
    END;
    $$

    DELIMITER ; 
    ```
    ```SQL
    SELECT fn_add(2, 3);

    SELECT fn_add(22, NULL);

    SELECT ename, sal, comm, fn_add(sal, comm) FROM emp;
    -- fn_add() executed for each row of the emp & produce result.
    ```
* Example 2: Capitalize first letter of the given word and remaining letters should become small case.
    - e.g. sunBEAM --> fn --> Sunbeam
    ```SQL
    DELIMITER $$

    CREATE FUNCTION fn_initcap(p_str VARCHAR(40))
    RETURNS VARCHAR(40)
    DETERMINISTIC
    BEGIN
        DECLARE v_first CHAR(1) DEFAULT SUBSTRING(p_str, 1, 1);
        DECLARE v_rest VARCHAR(39) DEFAULT SUBSTRING(p_str, 2);
        DECLARE v_result VARCHAR(40);
        SET v_result = CONCAT( UPPER(v_first), LOWER(v_rest) );
        RETURN v_result;
    END;
    $$

    DELIMITER ;
    ```

    ```SQL
    SELECT fn_initcap('sunBEAM');

    SELECT ename, fn_initcap(ename) FROM emp;
    ```
* Example 3: Find number of years from today to the given date.
    ```SQL
    DELIMITER $$

    CREATE FUNCTION fn_yeardiff(p_date DATE)
    RETURNS INT
    NOT DETERMINISTIC
    BEGIN
        DECLARE v_res INT;
        SET v_res = TIMESTAMPDIFF(YEAR, p_date, NOW());
        RETURN v_res;
    END;
    $$

    DELIMITER ;
    ```
    ```SQL
    SELECT fn_yeardiff('2000-01-01'); -- 26

    SELECT ename, hire, fn_yeardiff(hire) FROM emp;
    ```

* Show functions.
    ```SQL
    SHOW FUNCTION STATUS LIKE 'fn_%';

    SHOW CREATE FUNCTION fn_yeardiff;
    ```
* Drop function
    ```SQL
    DROP FUNCTION fn_name;

    DROP FUNCTION IF EXISTS fn_name;
    ```