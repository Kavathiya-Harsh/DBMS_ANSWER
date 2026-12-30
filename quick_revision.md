# DBMS University Exam -- Easy Study Notes

**Subject:** Database Management Systems (DBMS)\
**Level:** University end-semester examination

## How to write answers in the exam

-   **3 marks:** Write a short definition and 2--4 important points. Add
    an example if possible.
-   **6 marks:** Write the definition, explain the points step by step,
    draw a diagram, and give an example.
-   Underline important words such as **Primary Key, Normalization,
    ACID, Deadlock** and **Query Optimization**.

------------------------------------------------------------------------

# SECTION B -- 3-MARK QUESTIONS

## Q3. Differentiate between DELETE, TRUNCATE and DROP.

| Basis | DELETE | TRUNCATE | DROP |
|---|---|---|---|
| Meaning | Removes selected rows or all rows. | Removes all rows from a table. | Removes the complete table. |
| WHERE clause | Can use `WHERE` to select rows. | Cannot use `WHERE`. | Cannot use `WHERE`. |
| Table structure | Remains in the database. | Remains in the database. | Is removed from the database. |
| Command type | DML | DDL (in PostgreSQL) | DDL |
| Use | Remove specific records. | Empty a table quickly. | Remove a table permanently. |

**Example:**
```sql
DELETE FROM Student WHERE id = 5;
TRUNCATE TABLE Student;
DROP TABLE Student;
```

**Remember:** DELETE removes rows, TRUNCATE empties the table, and DROP removes the table itself.

**Example:**

``` sql
DELETE FROM Student WHERE id = 5;
TRUNCATE TABLE Student;
DROP TABLE Student;
```

**Remember:** DELETE removes rows, TRUNCATE empties a table, and DROP
removes the table itself.

## Q4. Differentiate between WHERE and HAVING.

| Basis | WHERE | HAVING |
|---|---|---|
| Purpose | Filters individual rows. | Filters groups of rows. |
| Used with | Used before `GROUP BY`. | Usually used after `GROUP BY`. |
| Aggregate functions | Normally cannot use aggregate functions directly. | Can use aggregate functions such as `COUNT()` and `AVG()`. |
| When applied | Filters rows before grouping. | Filters groups after grouping. |
| Example | `WHERE salary > 20000` | `HAVING AVG(salary) > 30000` |

**Remember:** WHERE filters rows; HAVING filters groups.

## Q5. Differentiate between INNER JOIN and LEFT JOIN.

| Basis | INNER JOIN | LEFT JOIN |
|---|---|---|
| Result | Returns only matching rows from both tables. | Returns every row from the left table and matching rows from the right table. |
| Unmatched rows | Does not show unmatched rows. | Keeps unmatched left-table rows. |
| NULL values | Does not add NULL values for unmatched rows. | Shows `NULL` in right-table columns when no match exists. |
| Number of rows | May return fewer rows. | Returns at least all rows from the left table (before any extra filtering). |
| Use | When only matching data is needed. | When all left-table records are needed. |

**Remember:** INNER = matching rows only; LEFT = all left-table rows.

## Q6. What is normalization? Why is it needed?

**Normalization** means arranging data into tables properly to reduce
repeated data.

**Why is it needed?** 1. Reduces duplicate data. 2. Prevents insert,
update and delete problems. 3. Keeps data correct and consistent. 4.
Makes tables easier to manage.

**Example:** Keep department details in a separate Department table
instead of repeating the department name for every employee.

## Q7. Define 2NF and 3NF.

**Second Normal Form (2NF):** 1. The table must first be in 1NF. 2.
Every non-key attribute must depend on the whole candidate key. 3. There
must be no partial dependency.

**Third Normal Form (3NF):** 1. The table must first be in 2NF. 2. There
should be no unwanted transitive dependency. 3. A non-key column should
not depend on another non-key column.

**Remember:** 2NF removes partial dependency; 3NF removes transitive
dependency.

## Q9. Define the ACID properties.

ACID properties make database transactions safe and reliable.

1.  **Atomicity:** A transaction is completed fully or not done at all.
2.  **Consistency:** A transaction keeps the database correct and valid.
3.  **Isolation:** Transactions do not disturb each other while running.
4.  **Durability:** Once data is committed, it remains saved even after
    a system failure.

**Example:** In a bank transfer, money must be deducted from one account
and added to another. Both steps must happen, or neither happens.

## Q10. What is an index? Differentiate between clustered and non-clustered indexes.

An **index** helps the database find records faster without checking
every row.

| Basis | Clustered Index | Non-Clustered Index |
|---|---|---|
| Storage | The table data is organized according to the index order. | The index is stored separately from the table data and points to the rows. |
| Number | Usually, a table can have only one clustered data order. | A table can have multiple non-clustered indexes. |
| Searching | Often useful for range searches. | Useful for searching by different columns. |
| Extra storage | Does not need a separate row-location structure in the same way as a non-clustered index. | Needs extra storage for the index. |


**PostgreSQL note:** PostgreSQL's `CLUSTER` command rearranges a table
using an index once. It does not automatically keep the table in that
order after every update.

## Q11. State two disadvantages of creating too many indexes.

1.  **Slower updates:** INSERT, UPDATE and DELETE may take longer
    because indexes also need updating.
2.  **More storage:** Indexes use extra disk space and memory.
3.  **More maintenance:** Indexes need to be maintained.

**Remember:** Create indexes on useful columns, not every column.

## Q12. Explain COMMIT, ROLLBACK and SAVEPOINT.

-   **COMMIT:** Saves all changes made in the transaction.
-   **ROLLBACK:** Cancels changes that have not been committed.
-   **SAVEPOINT:** Creates a point in a transaction where we can go back
    without cancelling the whole transaction.

``` sql
BEGIN;
UPDATE Account SET balance = balance - 500 WHERE account_id = 1;
SAVEPOINT after_debit;
UPDATE Account SET balance = balance + 500 WHERE account_id = 2;
ROLLBACK TO SAVEPOINT after_debit;
COMMIT;
```

## Q13. What is a transaction? Name its states.

A **transaction** is one complete unit of database work. It may contain
one or more operations.

**Transaction states:** 1. Active -- transaction is running. 2.
Partially committed -- the last operation has finished, but commit is
not yet fully confirmed. 3. Committed -- transaction completed
successfully. 4. Failed -- an error stopped the transaction. 5. Aborted
-- changes are cancelled. 6. Terminated -- transaction leaves the
system.

## Q14. What is database clustering?

**Database clustering** means connecting multiple database servers so
they work together to improve availability and reliability. It may also
improve performance.

**Main points:** 1. Multiple servers or nodes work together. 2. If one
server fails, another can take over. 3. Work or read requests can be
shared between servers.

**Example:** A bank may keep a main database server and a standby
server. If the main server fails, the standby can take over.

## Q15. Differentiate between partitioning and sharding.

| Basis | Partitioning | Sharding |
|---|---|---|
| Meaning | Divides a large table into smaller parts. | Divides data and distributes it across multiple database servers. |
| Location | Partitions may be stored on the same server. | Shards are commonly stored on different servers. |
| Main purpose | Makes large tables easier to manage and can improve query performance. | Helps a system handle more data and users by using multiple servers. |
| Distribution | Data is divided inside a database system. | Data is distributed across separate database servers. |
| Example | Divide orders by year: 2024, 2025 and 2026. | Store customers A–F on one server and G–L on another. |

**Remember:** Partitioning = splitting a table; sharding = spreading data across servers.

## Q16. What is a shard key? Why is its choice important?

A **shard key** is a column used to decide which server will store a
record.

**Importance:** 1. Distributes data between servers. 2. Helps avoid
putting too much data on one server. 3. Helps the database find the
correct server. 4. A poor shard key can make some servers too busy.

**Example:** `customer_id` can be used to distribute customers across
servers.

## Q17. Name the types of partitioning.

1.  **Range partitioning:** Divides rows using value ranges.\
    Example: Orders from January to March.
2.  **List partitioning:** Divides rows using a fixed list of values.\
    Example: Customers from Gujarat, Maharashtra and Rajasthan.
3.  **Hash partitioning:** Uses a hash function to spread rows across
    partitions.\
    Example: Distributing student records into four partitions.

**Remember:** Range = value range; List = listed values; Hash = hash
function.

## Q18. What is PostgreSQL? Name two key features.

**PostgreSQL** is a free, open-source database management system used to
store and manage data.

**Features:** 1. Supports SQL and ACID transactions. 2. Supports data
types such as JSONB and arrays. 3. Supports indexes, views and stored
functions. 4. Allows multiple users to work with data safely.

## Q20. Differentiate between JSON and JSONB in PostgreSQL.

| Basis | JSON | JSONB |
|---|---|---|
| Storage | Stores JSON data as text. | Stores JSON data in a decomposed binary format. |
| Spaces and key order | Preserves spaces and the original key order. | Does not preserve spaces or the original key order. |
| Insertion | Usually faster to insert because the input text is stored. | May take longer to insert because the data is converted. |
| Searching | Searching can be slower. | Usually faster for searching and supports indexing. |
| Best use | Useful when the original JSON text format must be preserved. | Useful when JSON data is searched or processed frequently. |


``` sql
CREATE TABLE products (
    details JSON,
    searchable_details JSONB
);
```

## Q23. Define microservices architecture.

**Microservices architecture** means dividing a large application into
small, independent services. Each service does one particular job.

**Features:** 1. Each service can work independently. 2. Each service
handles a specific task. 3. Services communicate using APIs or messages.
4. Each service can be updated or scaled separately.

**Example:** An online shopping application can have separate user,
product, order and payment services.

## Q24. What is the role of an API gateway?

An **API gateway** is the entry point between the client and
microservices.

**Functions:** 1. Sends requests to the correct service. 2. Checks user
login and permissions. 3. Controls the number of requests. 4. Can
collect responses from different services.

**Flow:** Client → API Gateway → Required Microservice → Response.

## Q25. Differentiate between monolithic and microservices architecture.

| Basis | Monolithic Architecture | Microservices Architecture |
|---|---|---|
| Structure | The whole application is built as one unit. | The application is divided into small independent services. |
| Connection | All parts are closely connected. | Services communicate using APIs or messages. |
| Deployment | Usually, the whole application is deployed together. | Each service can be deployed separately. |
| Scaling | Usually, the whole application is scaled together. | Each service can be scaled separately. |
| Example | One application handles users, products, orders and payments. | Separate services handle users, products, orders and payments. |

## Q26. Differentiate between a super key and a candidate key.

| Basis | Super Key | Candidate Key |
|---|---|---|
| Meaning | One or more attributes that uniquely identify a row. | A minimal super key that uniquely identifies a row. |
| Extra attributes | May contain extra, unnecessary attributes. | Does not contain unnecessary attributes. |
| Minimality | Need not be minimal. | Must be minimal. |
| Number | A table can have many super keys. | A table can have one or more candidate keys. |
| Example | `{student_id, name}` | `{student_id}` (if `student_id` is unique) |

**Remember:** Every candidate key is a super key, but every super key is not a candidate key.

## Q27. Differentiate between a primary key and a foreign key.

| Basis | Primary Key | Foreign Key |
|---|---|---|
| Purpose | Uniquely identifies each row in a table. | Connects one table with another table. |
| Duplicate values | Cannot contain duplicate values. | Can contain duplicate values. |
| NULL values | Cannot contain `NULL`. | Can contain `NULL` unless a `NOT NULL` rule is applied. |
| Number in a table | A table has one primary-key constraint (which may contain multiple columns). | A table can have multiple foreign-key constraints. |
| Main role | Maintains entity integrity. | Maintains referential integrity. |

**Example:** `Department.dept_id` is a primary key. `Employee.dept_id` can be a foreign key referring to it.

**Example:** `Department.dept_id` is a primary key. `Employee.dept_id`
can be a foreign key referring to it.

## Q31. State the condition for BCNF. How does it differ from 3NF?

**BCNF condition:** A table is in BCNF when the left side of every
non-trivial functional dependency is a super key.

| Basis | 3NF | BCNF |
|---|---|---|
| Rule | For every non-trivial FD, the determinant is a super key OR the dependent attribute is prime. | For every non-trivial FD, the determinant must be a super key. |
| Strictness | Less strict. | Stricter than 3NF. |
| Redundancy | Some redundancy may remain. | Removes more redundancy caused by functional dependencies. |

**Remember:** Every BCNF table is in 3NF, but every 3NF table is not necessarily in BCNF.

## Q34. List the steps of query processing.

1.  **Parsing and validation:** Checks SQL grammar, table names, column
    names and permissions.
2.  **Translation:** Converts SQL into an internal form.
3.  **Optimization:** Finds an efficient way to run the query.
4.  **Execution:** Runs the query and returns the result.

**Flow:** SQL Query → Parsing → Translation → Optimization → Execution →
Result.

## Q35. What is query optimization? Why is it needed?

**Query optimization** means choosing an efficient plan to run an SQL
query.

**Why is it needed?** 1. Reduces query execution time. 2. Saves CPU and
memory. 3. Reduces unnecessary disk reading. 4. Improves performance,
especially for large databases.

**Example:** An index can help find a few matching rows without checking
the whole table.

## Q39. What is a deadlock? State one method to handle it.

A **deadlock** happens when two or more transactions wait for each other
and cannot continue.

**Example:** - T1 locks Row A and waits for Row B. - T2 locks Row B and
waits for Row A. - Both are waiting for each other.

**Handling method -- Detection and recovery:** The DBMS detects the
deadlock, cancels one transaction and releases its locks.

## Q40. Differentiate between a shared lock and an exclusive lock.

| Basis | Shared Lock (S) | Exclusive Lock (X) |
|---|---|---|
| Purpose | Used when a transaction reads data. | Used when a transaction changes data. |
| Number of transactions | Multiple transactions can hold shared locks on the same data. | Only one transaction can hold an exclusive lock on the same data. |
| Other shared locks | Allows other transactions to take shared locks. | Does not allow other transactions to take shared locks. |
| Other exclusive locks | Does not allow another transaction to take an exclusive lock. | Does not allow another transaction to take an exclusive lock. |
| Example | Two users read the same bank balance. | One transaction updates a bank balance. |


**Example:** Two users can read the same bank balance. To update it, a
transaction needs an exclusive lock.

------------------------------------------------------------------------

# SECTION C -- 6-MARK QUESTIONS

## Q1. Explain the components of the ER model with notations. Draw a Hospital Management ER diagram.

### Definition

The **ER model (Entity--Relationship model)** is used to plan a
database. It shows objects, their details and how they are connected.

### Main components

  -----------------------------------------------------------------------
  Component               Easy meaning            Symbol
  ----------------------- ----------------------- -----------------------
  Entity                  A real-world object,    Rectangle
                          such as Patient         

  Weak entity             An entity that depends  Double rectangle
                          on another entity       

  Attribute               A property, such as     Oval
                          patient name            

  Key attribute           Attribute that uniquely Underlined oval
                          identifies a record     

  Multivalued attribute   Attribute with more     Double oval
                          than one value          

  Derived attribute       Attribute calculated    Dashed oval
                          from another value      

  Relationship            Connection between      Diamond
                          entities                

  Identifying             Connection between a    Double diamond
  relationship            weak entity and its     
                          owner                   
  -----------------------------------------------------------------------

**Cardinality:** 1:1, 1:N and M:N show how many records can be
connected.

### Hospital ER diagram (simple text form)

``` text
[PATIENT] 1 ------< BOOKS >------ N [APPOINTMENT]
 patient_id (PK)                    appointment_id (PK)
 name                               date_time
 phone                              status
                                         |
                                         | N
                                         |
                                         1
                                     [DOCTOR]
                                     doctor_id (PK)
                                     name
                                     specialization
                                         |
                                         | N
                                         |
                                         1
                                  [DEPARTMENT]
                                  department_id (PK)
                                  dept_name

[PATIENT] 1 ------< HAS >------ N [MEDICAL_RECORD]
                                  record_id (PK)
                                  record_date
                                  diagnosis
```

### Explanation

1.  Patient stores patient information.
2.  Doctor stores doctor information.
3.  Department stores department details.
4.  Appointment connects a patient and a doctor at a particular time.
5.  One patient can have many medical records.

**Conclusion:** An ER diagram gives a clear plan before creating
database tables.

## Q2. SQL queries for Employee and Department.

**Tables:** - `Employee(emp_id, name, salary, dept_id)` -
`Department(dept_id, dept_name)`

### (a) Show employees with their department names.

``` sql
SELECT e.emp_id, e.name, d.dept_name
FROM Employee e
JOIN Department d
ON e.dept_id = d.dept_id;
```

**Easy explanation:** JOIN matches employees and departments using the
same `dept_id`.

### (b) Find the average salary of each department.

``` sql
SELECT d.dept_id, d.dept_name,
       AVG(e.salary) AS average_salary
FROM Department d
LEFT JOIN Employee e
ON d.dept_id = e.dept_id
GROUP BY d.dept_id, d.dept_name;
```

**Easy explanation:** GROUP BY makes one group for each department. AVG
finds the average salary.

### (c) Show departments having more than 5 employees.

``` sql
SELECT d.dept_id, d.dept_name,
       COUNT(e.emp_id) AS employee_count
FROM Department d
JOIN Employee e
ON d.dept_id = e.dept_id
GROUP BY d.dept_id, d.dept_name
HAVING COUNT(e.emp_id) > 5;
```

**Easy explanation:** COUNT counts employees. HAVING shows only
departments with more than five employees.

### (d) Find the second-highest different salary.

``` sql
SELECT MAX(salary) AS second_highest_salary
FROM Employee
WHERE salary < (SELECT MAX(salary) FROM Employee);
```

**Easy explanation:** First find the highest salary. Then find the
highest salary below it.

### (e) Show departments that have no employees.

``` sql
SELECT d.dept_id, d.dept_name
FROM Department d
LEFT JOIN Employee e
ON d.dept_id = e.dept_id
WHERE e.emp_id IS NULL;
```

**Easy explanation:** LEFT JOIN keeps all departments. Departments with
no matching employee have NULL in the employee columns.

## Q3. Explain SQL joins and correlated/non-correlated subqueries.

### 1. What is a JOIN?

A **JOIN** combines information from two or more tables using a related
column.

Assume: - `Employee(emp_id, name, manager_id, dept_id)` -
`Department(dept_id, dept_name)`

### Types of JOIN

**(a) INNER JOIN:** Shows only matching records.

``` sql
SELECT e.name, d.dept_name
FROM Employee e
INNER JOIN Department d
ON e.dept_id = d.dept_id;
```

**(b) LEFT JOIN:** Shows all records from the left table and matching
records from the right table.

``` sql
SELECT e.name, d.dept_name
FROM Employee e
LEFT JOIN Department d
ON e.dept_id = d.dept_id;
```

**(c) RIGHT JOIN:** Shows all records from the right table and matching
records from the left table.

``` sql
SELECT e.name, d.dept_name
FROM Employee e
RIGHT JOIN Department d
ON e.dept_id = d.dept_id;
```

**(d) FULL OUTER JOIN:** Shows matching records and also unmatched
records from both tables.

``` sql
SELECT e.name, d.dept_name
FROM Employee e
FULL OUTER JOIN Department d
ON e.dept_id = d.dept_id;
```

**(e) CROSS JOIN:** Combines every row of the first table with every row
of the second table.

``` sql
SELECT e.name, d.dept_name
FROM Employee e
CROSS JOIN Department d;
```

**(f) SELF JOIN:** Joins a table with itself. It can show an employee
and their manager.

``` sql
SELECT e.name AS employee, m.name AS manager
FROM Employee e
LEFT JOIN Employee m
ON e.manager_id = m.emp_id;
```

### 2. Types of subqueries

**Non-correlated subquery:** The inner query works independently of the
outer query.

``` sql
SELECT name, salary
FROM Employee
WHERE salary > (SELECT AVG(salary) FROM Employee);
```

**Correlated subquery:** The inner query uses a value from the outer
query.

``` sql
SELECT e.name, e.salary, e.dept_id
FROM Employee e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM Employee e2
    WHERE e2.dept_id = e.dept_id
);
```

**Remember:** A normal subquery works independently. A correlated
subquery depends on the outer query's row.

## Q4. Explain 1NF, 2NF, 3NF and BCNF with examples.

### 1. First Normal Form (1NF)

A table is in **1NF** when each cell contains only one value. There
should be no list of values in one cell.

**Not in 1NF:**

  StudentID   Name   Phone
  ----------- ------ ----------
  1           Ravi   111, 222

**In 1NF:**

  StudentID   Name   Phone
  ----------- ------ -------
  1           Ravi   111
  1           Ravi   222

### 2. Second Normal Form (2NF)

A table is in **2NF** when: 1. It is already in 1NF. 2. Every non-key
column depends on the complete candidate key. 3. There is no partial
dependency.

Example:
`Enrollment(StudentID, CourseID, StudentName, CourseName, Grade)`

The key is `(StudentID, CourseID)`.

-   `StudentID → StudentName`
-   `CourseID → CourseName`
-   `(StudentID, CourseID) → Grade`

StudentName depends only on StudentID, and CourseName depends only on
CourseID. These are partial dependencies.

**Divide the table into:**

``` text
Student(StudentID, StudentName)
Course(CourseID, CourseName)
Enrollment(StudentID, CourseID, Grade)
```

### 3. Third Normal Form (3NF)

A table is in **3NF** when: 1. It is already in 2NF. 2. It has no
unwanted transitive dependency.

Example: `Employee(EmpID, EmpName, DeptID, DeptName)`

-   `EmpID → EmpName, DeptID`
-   `DeptID → DeptName`

DeptName depends on DeptID, not directly on the employee key.

**Divide the table into:**

``` text
Employee(EmpID, EmpName, DeptID)
Department(DeptID, DeptName)
```

### 4. Boyce-Codd Normal Form (BCNF)

A table is in **BCNF** when the left side of every non-trivial
functional dependency is a super key.

**Remember:** BCNF is stricter than 3NF.

### Normalization flow

``` text
1NF  →  2NF  →  3NF  →  BCNF
 |        |        |        |
Single   Remove   Remove   Every
values   partial  transitive determinant
         dependency dependency is a super key
```

**Benefits:** Reduces repeated data and prevents insertion, update and
deletion problems.

## Q5. Explain functional dependencies and attribute closure. Find the candidate key of R(A,B,C,D).

### 1. Functional dependency

A **functional dependency** `X → Y` means that X decides the value of Y.

Example: `StudentID → StudentName`.

### 2. Attribute closure

The **closure** of A, written as `A+`, means all attributes that can be
found using A and the given dependencies.

### 3. Find the candidate key

Given: - A → B - B → C - C → D

Find A+:

``` text
Start: A+ = {A}
A → B: A+ = {A, B}
B → C: A+ = {A, B, C}
C → D: A+ = {A, B, C, D}
```

A+ contains all attributes. Therefore, **A is the candidate key**.

### 4. Data anomalies

1.  **Insertion anomaly:** Cannot add some information without adding
    unrelated information.
2.  **Update anomaly:** The same information appears in many rows, so
    all copies must be updated.
3.  **Deletion anomaly:** Deleting one record may accidentally remove
    other important information.

**Conclusion:** Functional dependencies help us find keys and design
better tables.

## Q6. Explain ACID properties with a bank transfer example.

A **transaction** is a group of database operations treated as one unit.

Example: Transfer ₹1,000 from Account A to Account B.

``` sql
BEGIN;

UPDATE Account
SET balance = balance - 1000
WHERE account_id = 'A';

UPDATE Account
SET balance = balance + 1000
WHERE account_id = 'B';

COMMIT;
```

### ACID properties

1.  **Atomicity:** Both operations happen, or neither happens. If adding
    money to B fails, the deduction from A is cancelled.
2.  **Consistency:** The transaction keeps the database correct and
    follows its rules.
3.  **Isolation:** Other transactions should not see an incomplete
    transfer.
4.  **Durability:** After COMMIT, the transfer remains saved even if the
    system restarts.

**Remember:** - A = All or nothing - C = Correct data - I = No improper
interference - D = Data saved permanently

## Q7. Explain transaction states and concurrency problems.

### 1. Transaction states

1.  **Active:** Transaction is running.
2.  **Partially committed:** Last operation has finished, but commit is
    not fully confirmed.
3.  **Committed:** Transaction completed successfully.
4.  **Failed:** Transaction stopped because of an error.
5.  **Aborted:** Transaction changes have been rolled back.
6.  **Terminated:** Transaction has finished and left the system.

### 2. Simple state flow

``` text
Active → Partially Committed → Committed → Terminated
  |
  | Error
  v
Failed → Rollback → Aborted → Terminated
```

### 3. Concurrency problems

**(a) Lost update:** Two transactions update the same data. One update
overwrites the other.

**(b) Dirty read:** A transaction reads changes that another transaction
has not committed yet.

**(c) Non-repeatable read:** A transaction reads the same row twice but
gets different values because another transaction changed it.

**(d) Phantom read:** Running the same search again returns extra or
missing rows because another transaction inserted or deleted matching
rows.

**Conclusion:** Locks and isolation levels help control problems when
many transactions run together.

## Q8. Explain partitioning and its types with a PostgreSQL example.

### 1. Definition

**Partitioning** means dividing a large table into smaller parts called
partitions. The parts together form the main table.

### 2. Main forms

-   **Horizontal partitioning:** Divides rows. Each partition has the
    same columns but different rows.
-   **Vertical partitioning:** Divides columns into separate tables or
    structures.

### 3. Types of partitioning

1.  **Range:** Divides data by ranges, such as dates.
2.  **List:** Divides data by listed values, such as regions.
3.  **Hash:** Uses a hash function to spread rows between partitions.

### 4. PostgreSQL range partitioning example

``` sql
CREATE TABLE orders (
    order_id BIGINT,
    order_date DATE NOT NULL,
    amount NUMERIC(10,2)
) PARTITION BY RANGE (order_date);

CREATE TABLE orders_2026_q1
PARTITION OF orders
FOR VALUES FROM ('2026-01-01') TO ('2026-04-01');

CREATE TABLE orders_2026_q2
PARTITION OF orders
FOR VALUES FROM ('2026-04-01') TO ('2026-07-01');

INSERT INTO orders VALUES
(1, '2026-02-10', 1500.00),
(2, '2026-05-12', 2200.00);

SELECT * FROM orders
WHERE order_date >= '2026-04-01'
AND order_date < '2026-07-01';
```

### 5. Diagram

``` text
             ORDERS (Main Table)
                     |
             Partition by date
                     |
          +----------+----------+
          |                     |
        Q1 2026               Q2 2026
       Jan–Mar                Apr–Jun
```

**Advantages:** Makes large tables easier to manage and can help queries
that filter by the partition column.

## Q9. Explain advanced PostgreSQL features with examples.

### 1. JSONB

JSONB stores JSON data in a binary format. It is useful for searching
and indexing JSON data.

``` sql
CREATE TABLE items (
    id INT,
    details JSONB
);

INSERT INTO items VALUES
(1, '{"brand":"ABC","price":500}');

SELECT details->>'brand' AS brand
FROM items;
```

### 2. Arrays

Arrays store multiple values of the same type in one column.

``` sql
CREATE TABLE courses (
    course_id INT,
    tags TEXT[]
);

INSERT INTO courses
VALUES (1, ARRAY['SQL', 'DBMS', 'PostgreSQL']);

SELECT * FROM courses
WHERE 'DBMS' = ANY(tags);
```

### 3. CTE (Common Table Expression)

A CTE is a temporary named result created using `WITH`. It makes long
queries easier to read.

``` sql
WITH high_salary AS (
    SELECT * FROM Employee
    WHERE salary > 50000
)
SELECT name, salary
FROM high_salary;
```

### 4. Window functions

Window functions calculate values across related rows without combining
them into one row per group.

``` sql
SELECT name, dept_id, salary,
       RANK() OVER (
           PARTITION BY dept_id
           ORDER BY salary DESC
       ) AS salary_rank
FROM Employee;
```

### 5. Extensions

Extensions add extra features to PostgreSQL. For example, `pg_trgm`
helps with text similarity searching.

``` sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
```

**Remember:** JSONB = JSON data; Arrays = multiple values; CTE = named
query result; Window function = calculation across rows; Extension =
extra feature.

## Q10. Explain microservices architecture. Compare it with monolithic architecture.

### 1. Definition

**Microservices architecture** divides a large application into small
independent services. Each service performs a particular job.

### 2. Components

1.  **Services:** Separate parts such as User, Product, Order and
    Payment.
2.  **API Gateway:** Receives client requests and sends them to the
    correct service.
3.  **Service Registry:** Keeps details about available services.
4.  **Message Broker:** Helps services send messages to each other.

### 3. Diagram

``` text
             +-----------+
             |  Client   |
             +-----------+
                   |
                   v
             +-----------+
             | API       |
             | Gateway   |
             +-----------+
              /    |    \
             v     v     v
          User   Order  Product
         Service Service Service
              \    |    /
               Message
               Broker
```

### 4. Monolithic vs Microservices

  -----------------------------------------------------------------------
  Monolithic                          Microservices
  ----------------------------------- -----------------------------------
  Whole application is one unit.      Application has separate services.

  Usually scaled as a whole.          Each service can be scaled
                                      separately.

  Simpler to start and deploy.        More complex to manage.

  A failure may affect the whole      Some failures may be limited to one
  application.                        service.
  -----------------------------------------------------------------------

**Advantages:** Services can be developed, deployed and scaled
separately.\
**Challenges:** Communication, monitoring and data management are more
complex.

## Q13. Find the candidate key, highest normal form and 3NF decomposition for R(A,B,C,D,E).

Given: - A → B - B → C - CD → E

### 1. Find the candidate key

Try AD:

``` text
Start:       (AD)+ = {A, D}
A → B:       {A, B, D}
B → C:       {A, B, C, D}
CD → E:      {A, B, C, D, E}
```

AD gives all attributes, so AD is a super key.

Check smaller sets: - A+ = {A, B, C}; it does not contain D or E. - D+ =
{D}; it does not contain the other attributes.

Therefore, **AD is the candidate key**.

### 2. Highest normal form

-   Assume all values are atomic, so the relation is in 1NF.
-   A → B is a partial dependency because A is only part of the
    candidate key AD.
-   B is a non-prime attribute.
-   Therefore, the relation is not in 2NF.

**Highest normal form: 1NF.**

### 3. 3NF decomposition

``` text
R1(A, B)
R2(B, C)
R3(C, D, E)
R4(A, D)
```

-   R1 keeps A → B.
-   R2 keeps B → C.
-   R3 keeps CD → E.
-   R4 contains the candidate key AD.

**Conclusion:** Candidate key = AD. The original relation is in 1NF, and
the above tables give a dependency-preserving 3NF decomposition.

## Q15. Explain the steps of query processing with a diagram.

### Definition

**Query processing** means the steps a DBMS follows to understand an SQL
query, run it and return the result.

### Steps

1.  **Parsing and validation:** Checks the SQL syntax, table names,
    column names and permissions.
2.  **Translation:** Changes SQL into an internal form that the DBMS can
    process.
3.  **Optimization:** Selects an efficient way to run the query.
4.  **Execution:** Runs the selected plan and returns the result.

### Diagram

``` text
       SQL Query
           |
           v
   Parser / Validator
           |
           v
   Query Translator
           |
           v
    Query Optimizer
           |
           v
    Execution Engine
           |
           v
        Result
```

**Example:** For `SELECT * FROM Employee WHERE emp_id = 10;`, the DBMS
may use an index to find the employee quickly.

## Q16. SQL queries for Student and Course.

**Tables:** - `Student(student_id, name, marks, course_id)` -
`Course(course_id, course_name)`

### (a) Show each student with their course name.

``` sql
SELECT s.student_id, s.name, c.course_name
FROM Student s
JOIN Course c
ON s.course_id = c.course_id;
```

### (b) Find students with marks above the average.

``` sql
SELECT student_id, name, marks
FROM Student
WHERE marks > (SELECT AVG(marks) FROM Student);
```

### (c) Find the topper of each course.

``` sql
SELECT s.student_id, s.name, s.course_id, s.marks
FROM Student s
WHERE s.marks = (
    SELECT MAX(s2.marks)
    FROM Student s2
    WHERE s2.course_id = s.course_id
);
```

This can return more than one student if students have the same highest
marks.

### (d) Count students in each course.

``` sql
SELECT c.course_id, c.course_name,
       COUNT(s.student_id) AS total_students
FROM Course c
LEFT JOIN Student s
ON c.course_id = s.course_id
GROUP BY c.course_id, c.course_name;
```

### (e) Show courses with no students.

``` sql
SELECT c.course_id, c.course_name
FROM Course c
LEFT JOIN Student s
ON c.course_id = s.course_id
WHERE s.student_id IS NULL;
```

## Q19. Explain database clustering. Compare active-active and active-passive clusters. Describe failover.

### 1. Definition

**Database clustering** means connecting multiple database servers
(nodes) so the database service becomes more reliable and available.

### 2. Types

**Active-active:** - Multiple servers handle requests at the same
time. - Work can be shared between servers. - Needs careful coordination
between servers.

**Active-passive:** - One main server handles requests. - Another server
waits as a backup. - The backup takes over if the main server fails.

### 3. Comparison

  -----------------------------------------------------------------------
  Active-Active                       Active-Passive
  ----------------------------------- -----------------------------------
  Multiple nodes handle requests.     Main node handles requests; backup
                                      waits.

  Work can be shared.                 Mainly provides backup and
                                      recovery.

  Coordination is more complex.       Usually simpler to manage.

  Failed-node traffic is moved to     Backup is promoted after main-node
  healthy nodes.                      failure.
  -----------------------------------------------------------------------

### 4. Failover

**Failover** means switching the database service from a failed server
to a working server.

``` text
Normal:
Primary Database
       |
   Replication
       v
Standby Database

If primary fails:
Standby is promoted
       |
       v
Application uses new primary
```

**Important terms:** - **Replication:** Copies data to another server. -
**Load balancing:** Shares requests between servers. - **Health
monitoring:** Checks whether servers are working. - **Failover:** Moves
service to a healthy server.

## Q20. Explain sharding strategies with advantages and challenges.

### 1. Definition

**Sharding** means dividing table rows and storing the parts on
different database servers. Each server is called a shard.

### 2. Sharding strategies

**(a) Range-based sharding** - Divides data by ranges of values. -
Example: IDs 1--100,000 on Server 1 and 100,001--200,000 on Server 2. -
Advantage: Range searches can be easier. - Challenge: One server may
receive much more data or work.

**(b) Hash-based sharding** - Uses a hash function to select a server. -
Example: `hash(customer_id) % 4`. - Advantage: Can spread data more
evenly. - Challenge: Range searches are harder to direct to one shard.

**(c) Directory-based sharding** - Uses a lookup table to tell which
shard stores each record. - Advantage: Data can be moved between shards
more flexibly. - Challenge: The directory must be available and correct.

### 3. Simple diagram

``` text
          Incoming Data
                |
             Shard Key
                |
       +--------+--------+
       |        |        |
      Range    Hash   Directory
       |        |        |
       v        v        v
     Shards   Shards  Lookup Map
```

### 4. Advantages

1.  Supports adding more servers.
2.  Spreads storage and workload.
3.  Can improve performance.
4.  Helps a system handle more data and users.

### 5. Challenges

1.  Queries across multiple shards are harder.
2.  Some shards may become overloaded.
3.  Moving data between shards can be difficult.
4.  Backup and monitoring become more complex.

## Q21. Write employee SQL queries and explain query optimization.

Table: `Employees(employee_id, employee_name, department_id, salary)`.

### (a) Show employees earning more than 30,000.

``` sql
SELECT employee_id, employee_name, department_id, salary
FROM Employees
WHERE salary > 30000;
```

### (b) Show employees by department and salary from highest to lowest.

``` sql
SELECT employee_id, employee_name, department_id, salary
FROM Employees
ORDER BY department_id ASC, salary DESC;
```

### (c) How can query optimization help?

1.  **Indexes:** An index on salary may help find matching employees
    faster.
2.  **Statistics:** The DBMS uses statistics to estimate how many rows
    match.
3.  **Select needed columns:** Avoid fetching columns that are not
    required.
4.  **Sorting:** Sorting takes time; a suitable index may help some
    queries.
5.  **Execution plan:** `EXPLAIN` shows the plan chosen by PostgreSQL.

Example:

``` sql
CREATE INDEX idx_employees_salary
ON Employees(salary);

EXPLAIN
SELECT employee_id, employee_name, department_id, salary
FROM Employees
WHERE salary > 30000;
```

**Conclusion:** Query optimization tries to reduce unnecessary work and
make queries faster. Too many indexes also use storage and slow down
data changes.

## Q22. Explain PostgreSQL constraints with examples and importance.

### Definition

A **constraint** is a rule that controls what data can be stored in a
table.

### Types of constraints

**(a) PRIMARY KEY:** Uniquely identifies each row. It cannot be NULL.

``` sql
CREATE TABLE Student (
    student_id INT PRIMARY KEY,
    name TEXT
);
```

**(b) FOREIGN KEY:** Makes sure a value refers to an existing key in
another table.

``` sql
CREATE TABLE Enrollment (
    enrollment_id INT PRIMARY KEY,
    student_id INT REFERENCES Student(student_id)
);
```

**(c) UNIQUE:** Does not allow duplicate values in the column or
columns.

``` sql
CREATE TABLE Users (
    user_id INT PRIMARY KEY,
    email TEXT UNIQUE
);
```

**(d) NOT NULL:** Does not allow an empty/NULL value in the column.

``` sql
CREATE TABLE Department (
    dept_id INT PRIMARY KEY,
    dept_name TEXT NOT NULL
);
```

**(e) CHECK:** Allows only values that follow a condition.

``` sql
CREATE TABLE Product (
    product_id INT PRIMARY KEY,
    price NUMERIC(10,2) CHECK (price >= 0)
);
```

### Importance

1.  Keeps data correct.
2.  Prevents invalid or duplicate records.
3.  Maintains relationships between tables.
4.  Applies rules directly inside the database.

## Q25. Find department average salary and explain a correlated subquery.

Assume: `Employees(employee_id, employee_name, department_id, salary)`.

### (a) Find the average salary of each department.

``` sql
SELECT department_id,
       AVG(salary) AS average_salary
FROM Employees
GROUP BY department_id;
```

**Explanation:** GROUP BY makes a group for each department. AVG
calculates the average salary in each group.

### (b) Show employees earning more than their department's average.

``` sql
SELECT e.employee_id, e.employee_name,
       e.department_id, e.salary
FROM Employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM Employees e2
    WHERE e2.department_id = e.department_id
);
```

### (c) How does it work?

1.  The outer query selects an employee.
2.  The inner query finds the average salary for that employee's
    department.
3.  It compares the employee's salary with that average.
4.  It shows the employee if their salary is higher.

**Remember:** A correlated subquery uses a value from the outer query.

------------------------------------------------------------------------

# QUICK REVISION

## Important flows

**Query processing**

``` text
SQL → Parsing → Translation → Optimization → Execution → Result
```

**Transaction states**

``` text
Active → Partially Committed → Committed → Terminated
  |
 Failed → Rollback → Aborted → Terminated
```

**Normalization**

``` text
1NF → 2NF → 3NF → BCNF
```

**Microservices**

``` text
Client → API Gateway → Microservice → Response
```

**Partitioning and sharding**

``` text
Partitioning = Divide a table into smaller parts.
Sharding = Store data parts on different database servers.
```

## Important definitions to memorize

-   **Primary key:** Column(s) that uniquely identify each row.
-   **Foreign key:** Column(s) that refer to a key in another or the
    same table.
-   **Functional dependency:** X → Y means X decides the value of Y.
-   **Candidate key:** A smallest possible super key.
-   **Normalization:** Organizing tables to reduce repeated data and
    data problems.
-   **Transaction:** A group of database operations treated as one unit.
-   **Deadlock:** A situation where transactions wait for each other and
    cannot continue.
-   **Index:** A structure that helps find data faster.
-   **Partitioning:** Dividing a table into smaller parts.
-   **Sharding:** Distributing data across database servers.
-   **Query optimization:** Choosing an efficient way to run a query.
-   **API gateway:** Entry point that sends client requests to
    microservices.

## Exam checklist

### For 3-mark answers

-   Start with a definition.
-   Write 2--4 important points.
-   Add a short example when useful.

### For 6-mark answers

-   Start with a definition.
-   Explain using numbered points.
-   Draw a clear, labelled diagram when asked.
-   Write correct SQL when required.
-   Finish with an example or short conclusion.

### PostgreSQL reminders

-   Use `HAVING` to filter grouped results.
-   With a LEFT JOIN, use `COUNT(child.id)` to count matching child
    rows.
-   Use `IS NULL`, not `= NULL`.
-   Use `ORDER BY` when you need a particular output order.
-   `EXPLAIN ANALYZE` runs the query and measures it; be careful with
    statements that change data.
-   A second-highest salary query usually means the second-highest
    distinct salary.
