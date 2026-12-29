# DBMS University Exam – Complete Answer Sheet
**Selected Section B (3 marks) and Section C (6 marks)**  
**Subject:** Database Management Systems (DBMS) | **Level:** University end-semester examination

> **How to write in the exam**
> - **3 marks:** Write a definition, 2–4 important points, and a small example where possible.
> - **6 marks:** Start with a definition, explain the working/steps in numbered points, add the diagram, and finish with an example or conclusion.
> - Underline keywords such as *atomicity, candidate key, lossless decomposition, deadlock,* and *query optimization*.

**Question-number note:** Section C contains questions numbered 1–26 only. Your selected list includes “34”, which does not exist in Section C. I have answered all the other selected Section C questions and have not guessed which question 34 means.

---

# SECTION B – 3-MARK ANSWERS

## Q3. Differentiate between DELETE, TRUNCATE and DROP.

| Basis | DELETE | TRUNCATE | DROP |
|---|---|---|---|
| Meaning | Removes selected rows from a table. | Removes all rows from a table. | Removes the complete table object. |
| WHERE clause | Supported. | Not supported. | Not applicable. |
| Table structure | Retained. | Retained. | Removed. |
| Command type | DML | Commonly classified as DDL | DDL |
| Example | `DELETE FROM Student WHERE id=5;` | `TRUNCATE TABLE Student;` | `DROP TABLE Student;` |

**Key point:** DELETE can remove selected records, TRUNCATE quickly empties a table, whereas DROP removes the table definition and its data.

## Q4. Differentiate between WHERE and HAVING clauses.

1. **WHERE** filters individual rows before grouping.
2. **HAVING** filters groups after the `GROUP BY` operation.
3. Aggregate functions such as `COUNT()` and `AVG()` are normally used in HAVING, not directly in WHERE.

```sql
-- Filter rows before grouping
SELECT dept_id, AVG(salary)
FROM Employee
WHERE salary > 20000
GROUP BY dept_id;

-- Filter groups after grouping
SELECT dept_id, AVG(salary)
FROM Employee
GROUP BY dept_id
HAVING AVG(salary) > 50000;
```

**Conclusion:** WHERE filters rows; HAVING filters grouped results.

## Q5. Differentiate between INNER JOIN and LEFT JOIN.

- **INNER JOIN:** Returns only rows having matching values in both tables.
- **LEFT JOIN:** Returns every row from the left table and matching rows from the right table. If no match exists, right-table columns contain `NULL`.
- INNER JOIN may exclude unmatched records; LEFT JOIN preserves all left-table records.

```sql
SELECT e.name, d.dept_name
FROM Employee e
INNER JOIN Department d ON e.dept_id = d.dept_id;

SELECT e.name, d.dept_name
FROM Employee e
LEFT JOIN Department d ON e.dept_id = d.dept_id;
```

## Q6. What is normalization? Why is it needed?

**Normalization** is the process of organizing database tables to reduce data redundancy and avoid data anomalies.

**Need/advantages:**
1. Reduces duplicate data.
2. Prevents insertion, update and deletion anomalies.
3. Improves data consistency and integrity.
4. Organizes data into logically related tables.

**Example:** Store department details in a separate Department table instead of repeating the department name for every employee.

## Q7. Define 2NF and 3NF.

**Second Normal Form (2NF):**
1. A relation must first be in 1NF.
2. Every non-prime attribute must be fully functionally dependent on the whole candidate key.
3. It must not contain partial dependency on a proper subset of a candidate key.

**Third Normal Form (3NF):**
1. A relation must first be in 2NF.
2. It must not contain a transitive dependency of a non-prime attribute on a candidate key.
3. Formally, for every non-trivial FD `X → A`, either X is a super key or A is a prime attribute.

## Q9. Define the ACID properties.

ACID properties ensure reliable database transactions.

1. **Atomicity:** A transaction is completed fully or not at all.
2. **Consistency:** A transaction takes the database from one valid state to another.
3. **Isolation:** Concurrent transactions should not interfere improperly with one another.
4. **Durability:** Once committed, changes remain saved even after a system failure.

**Example:** During a bank transfer, money must be debited and credited together; both operations must succeed or both must be rolled back.

## Q10. What is an index? Differentiate between clustered and non-clustered indexes.

An **index** is a data structure that helps the DBMS locate rows faster without scanning the entire table.

| Clustered index | Non-clustered index |
|---|---|
| Determines or closely corresponds to the physical/logical storage order of table rows, depending on the DBMS. | Stored separately from the table data and contains row-location references. |
| Commonly only one clustered organization is possible per table. | Multiple non-clustered indexes can be created. |
| Useful for range retrieval in the indexed order. | Useful for searching through different columns. |

**PostgreSQL note:** PostgreSQL does not maintain a SQL Server-style clustered index automatically. `CLUSTER` physically rewrites a table once according to an index; later updates do not automatically preserve that order.

## Q11. State two disadvantages of creating too many indexes.

1. **Slower data modification:** INSERT, UPDATE and DELETE operations must also maintain relevant indexes.
2. **Extra storage:** Indexes consume disk space and memory/cache.
3. **Maintenance overhead:** Indexes require maintenance and can increase backup and administration costs.

**Conclusion:** Create indexes on columns that support frequent and selective queries, not on every column.

## Q12. Explain COMMIT, ROLLBACK and SAVEPOINT.

- **COMMIT:** Permanently saves all changes made in the current transaction.
- **ROLLBACK:** Cancels uncommitted changes and restores the previous transaction state.
- **SAVEPOINT:** Creates a named point inside a transaction to which a partial rollback can be performed.

```sql
BEGIN;
UPDATE Account SET balance = balance - 500 WHERE account_id = 1;
SAVEPOINT after_debit;
UPDATE Account SET balance = balance + 500 WHERE account_id = 2;
-- If a later step fails:
ROLLBACK TO SAVEPOINT after_debit;
COMMIT;
```

## Q13. What is a transaction? Name its states.

A **transaction** is a logical unit of database work consisting of one or more operations that must be treated as a single unit.

**Transaction states:**
1. Active
2. Partially committed
3. Committed
4. Failed
5. Aborted
6. Terminated

A transaction normally moves from Active to Partially Committed and then Committed. If an error occurs, it moves to Failed and then Aborted.

## Q14. What is database clustering?

**Database clustering** is the use of multiple database servers or nodes that work together to provide availability, reliability and/or performance.

**Main points:**
1. Data or database services are made available across multiple nodes using replication or shared storage, depending on the architecture.
2. If one node fails, another node may take over through failover.
3. Load balancing can distribute read requests across nodes.

**Example:** An online banking system may use a primary database and standby replica so service can recover if the primary server fails.

## Q15. Differentiate between partitioning and sharding.

| Partitioning | Sharding |
|---|---|
| Divides a table/database into smaller parts. | Distributes data across separate database servers or nodes. |
| Partitions may remain within one database server. | Shards are commonly placed on different machines. |
| Mainly improves manageability and query performance. | Supports horizontal scaling and distributes storage/workload. |
| Example: partition orders by year. | Example: customers A–F on one server and G–L on another. |

**Key point:** Sharding is a form of horizontal data distribution, while partitioning can be performed within a single database.

## Q16. What is a shard key? Why is its choice important?

A **shard key** is the column or combination of columns used to decide which shard stores a particular record.

**Importance:**
1. Distributes data and workload among shards.
2. A good key avoids uneven data distribution and hot spots.
3. It helps route queries directly to the required shard.
4. A poor key may cause cross-shard queries and overloaded nodes.

**Example:** `customer_id` can be used as a shard key to distribute customers across database nodes.

## Q17. Name the types of partitioning (range, list, hash).

1. **Range partitioning:** Rows are assigned according to value ranges, such as order dates from January to March.
2. **List partitioning:** Rows are assigned according to a predefined list of values, such as states or regions.
3. **Hash partitioning:** A hash function distributes rows across a fixed number of partitions to spread data more evenly.

## Q18. What is PostgreSQL? Name two key features.

**PostgreSQL** is a powerful, open-source object-relational database management system (ORDBMS).

**Key features:**
1. Supports SQL, transactions and ACID properties.
2. Supports advanced data types such as JSONB, arrays and user-defined types.
3. Provides extensibility, indexes, views and stored functions.
4. Supports concurrency using MVCC (Multi-Version Concurrency Control).

## Q20. Differentiate between JSON and JSONB in PostgreSQL.

| JSON | JSONB |
|---|---|
| Stores an exact textual copy of the input JSON. | Stores JSON in a decomposed binary format. |
| Preserves whitespace and object-key order in its stored text. | Does not preserve whitespace or object-key order. |
| Input is generally faster because it stores text. | Input can require extra conversion work. |
| Processing may require reparsing text. | Often faster for processing and supports indexing, including GIN. |

```sql
CREATE TABLE products (
  details JSON,
  searchable_details JSONB
);
```

## Q23. Define microservices architecture.

**Microservices architecture** is a software design approach in which an application is divided into small, independent services. Each service performs a specific business function and communicates with other services through APIs or messaging.

**Features:**
1. Services can be developed and deployed independently.
2. Each service focuses on a particular business capability.
3. Services communicate using HTTP APIs or message brokers.
4. Individual services can be scaled separately.

**Example:** An e-commerce application may have separate user, product, order and payment services.

## Q24. What is the role of an API gateway?

An **API gateway** is the entry point through which clients access services in a microservices architecture.

**Functions:**
1. Routes client requests to the correct service.
2. Handles authentication and authorization.
3. Can perform rate limiting and request validation.
4. May combine responses from multiple services and provide logging.

**Flow:** Client → API Gateway → Required Microservice → Response.

## Q25. Give two differences between monolithic and microservices architecture.

| Monolithic architecture | Microservices architecture |
|---|---|
| Application is developed and deployed as one unit. | Application is divided into independently deployable services. |
| Scaling often requires scaling the whole application. | Individual services can be scaled separately. |
| Components are usually more tightly coupled within one codebase. | Services communicate through defined APIs or messages. |
| A change may require redeploying the whole application. | A change may require redeploying only the affected service. |

## Q26. Differentiate between a super key and a candidate key.

- **Super key:** Any attribute or combination of attributes that uniquely identifies a row. It may contain extra attributes.
- **Candidate key:** A minimal super key; no attribute can be removed without losing uniqueness.

**Example:** If `student_id` uniquely identifies a student, then `{student_id}` and `{student_id, name}` are super keys. `{student_id}` is a candidate key because it is minimal.

## Q27. Differentiate between a primary key and a foreign key.

| Primary key | Foreign key |
|---|---|
| Uniquely identifies each row in its own table. | Refers to a primary key or unique key in another or the same table. |
| Must be unique and NOT NULL. | May contain duplicate values; NULL is allowed unless restricted. |
| A table has one primary-key constraint (possibly composite). | A table can have multiple foreign-key constraints. |
| Enforces entity integrity. | Enforces referential integrity. |

**Example:** `Department(dept_id)` is a primary key; `Employee(dept_id)` can be a foreign key referencing it.

## Q31. State the condition for BCNF. How does it differ from 3NF?

**BCNF condition:** A relation is in Boyce–Codd Normal Form if, for every non-trivial functional dependency `X → Y`, X is a super key.

**Difference:**
1. 3NF allows a dependency when the right-hand-side attribute is prime, even if the determinant is not a super key.
2. BCNF does not allow this exception.
3. Therefore, BCNF is stricter than 3NF and removes certain anomalies that may remain in 3NF.

## Q34. List the steps of query processing.

1. **Parsing and validation:** Checks SQL syntax, table names, column names and permissions.
2. **Translation:** Converts the SQL query into an internal representation such as a relational-algebra/query tree.
3. **Optimization:** Chooses an efficient execution plan, including join order and access paths.
4. **Execution:** Runs the selected plan and returns the result.

**Flow:** SQL Query → Parser/Translator → Query Optimizer → Execution Engine → Result.

## Q35. What is query optimization? Why is it needed?

**Query optimization** is the process of selecting an efficient execution plan for an SQL query from multiple possible plans.

**Why needed:**
1. Reduces query execution time.
2. Minimizes disk I/O, CPU and memory usage.
3. Chooses suitable indexes and join methods.
4. Improves performance for large databases.

**Example:** An index scan may be more efficient than a full table scan when a query selects a small number of rows.

## Q39. What is a deadlock? State one method to handle it.

A **deadlock** occurs when two or more transactions wait indefinitely for resources locked by one another.

**Example:**
- T1 locks row A and waits for row B.
- T2 locks row B and waits for row A.

**Handling method – detection and recovery:** The DBMS detects a cycle in a wait-for graph, selects a victim transaction, rolls it back and releases its locks.

Other approaches include prevention and timeout-based detection.

## Q40. Differentiate between a shared lock and an exclusive lock.

| Shared lock (S) | Exclusive lock (X) |
|---|---|
| Used when a transaction reads data. | Used when a transaction modifies data. |
| Multiple transactions can hold shared locks on the same item. | Only one transaction can hold an exclusive lock on an item. |
| Normally blocks an exclusive lock. | Blocks both shared and exclusive locks from other transactions. |

**Example:** Two users may read the same account balance simultaneously, but an update requires an exclusive lock.

---

# SECTION C – 6-MARK ANSWERS

## Q1. Explain the components of the ER model with notations. Draw an ER diagram for a Hospital Management System.

### 1. Definition
The **Entity–Relationship (ER) model** is a conceptual database design model used to represent real-world objects, their properties and the relationships between them.

### 2. Components and notations

| Component | Meaning | ER notation |
|---|---|---|
| Entity | Real-world object, e.g. Patient | Rectangle |
| Weak entity | Entity dependent on another entity | Double rectangle |
| Attribute | Property, e.g. patient_name | Oval |
| Key attribute | Uniquely identifies an entity | Underlined oval |
| Multivalued attribute | Can have multiple values | Double oval |
| Derived attribute | Calculated from another attribute | Dashed oval |
| Relationship | Association between entities | Diamond |
| Identifying relationship | Connects weak entity to owner | Double diamond |

**Cardinality:** 1:1, 1:N and M:N describe how many entity instances can participate in a relationship.

### 3. Hospital ER diagram

```text
 [PATIENT] 1 --------< BOOKS >-------- N [APPOINTMENT]
 patient_id (PK)                         appointment_id (PK)
 name                                    date_time
 phone                                   status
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

 [PATIENT] 1 --------< HAS >-------- N [MEDICAL_RECORD]
                                         record_id (PK)
                                         record_date
                                         diagnosis
```

### 4. Explanation
1. Patient stores patient details and is identified by `patient_id`.
2. Doctor stores doctor details and is identified by `doctor_id`.
3. Department stores department information.
4. Appointment connects a patient with a doctor at a particular date and time.
5. A patient can have many medical records.

**Conclusion:** The ER model provides a clear blueprint before converting the design into relational tables.

## Q2. SQL queries for Employee and Department.

**Given schema:**
- `Employee(emp_id, name, salary, dept_id)`
- `Department(dept_id, dept_name)`

### (a) List employees with department names

```sql
SELECT e.emp_id, e.name, d.dept_name
FROM Employee AS e
INNER JOIN Department AS d
  ON e.dept_id = d.dept_id;
```

**Explanation:** INNER JOIN matches each employee with the department having the same `dept_id`.

### (b) Find department-wise average salary

```sql
SELECT d.dept_id, d.dept_name,
       AVG(e.salary) AS average_salary
FROM Department AS d
LEFT JOIN Employee AS e
  ON d.dept_id = e.dept_id
GROUP BY d.dept_id, d.dept_name;
```

**Explanation:** GROUP BY creates one group per department. LEFT JOIN also retains departments without employees; their average is NULL.

### (c) Show departments having more than 5 employees

```sql
SELECT d.dept_id, d.dept_name,
       COUNT(e.emp_id) AS employee_count
FROM Department AS d
JOIN Employee AS e
  ON d.dept_id = e.dept_id
GROUP BY d.dept_id, d.dept_name
HAVING COUNT(e.emp_id) > 5;
```

**Explanation:** HAVING filters grouped departments after counting employees.

### (d) Find the second-highest distinct salary

```sql
SELECT MAX(salary) AS second_highest_salary
FROM Employee
WHERE salary < (SELECT MAX(salary) FROM Employee);
```

**Explanation:** The inner query finds the highest salary. The outer query finds the maximum salary below it. This returns the second-highest distinct salary.

### (e) List departments with no employees

```sql
SELECT d.dept_id, d.dept_name
FROM Department AS d
LEFT JOIN Employee AS e
  ON d.dept_id = e.dept_id
WHERE e.emp_id IS NULL;
```

**Explanation:** LEFT JOIN retains all departments. Unmatched employee columns are NULL, so the WHERE condition selects departments without employees.

## Q3. Explain SQL joins and correlated/non-correlated subqueries with examples.

### 1. SQL joins
A **JOIN** combines rows from two or more tables using a related column or join condition.

Assume `Employee(emp_id, name, manager_id, dept_id)` and `Department(dept_id, dept_name)`.

**(a) INNER JOIN:** Returns only matching rows.

```sql
SELECT e.name, d.dept_name
FROM Employee e
INNER JOIN Department d ON e.dept_id = d.dept_id;
```

**(b) LEFT JOIN:** Returns all left-table rows and matching right-table rows; unmatched right-side values are NULL.

```sql
SELECT e.name, d.dept_name
FROM Employee e
LEFT JOIN Department d ON e.dept_id = d.dept_id;
```

**(c) RIGHT JOIN:** Returns all right-table rows and matching left-table rows.

```sql
SELECT e.name, d.dept_name
FROM Employee e
RIGHT JOIN Department d ON e.dept_id = d.dept_id;
```

**(d) FULL OUTER JOIN:** Returns matched rows and unmatched rows from both tables.

```sql
SELECT e.name, d.dept_name
FROM Employee e
FULL OUTER JOIN Department d ON e.dept_id = d.dept_id;
```

**(e) CROSS JOIN:** Returns the Cartesian product; every row of the first table is combined with every row of the second.

```sql
SELECT e.name, d.dept_name
FROM Employee e
CROSS JOIN Department d;
```

**(f) SELF JOIN:** Joins a table with itself, commonly to show employee-manager relationships.

```sql
SELECT e.name AS employee, m.name AS manager
FROM Employee e
LEFT JOIN Employee m ON e.manager_id = m.emp_id;
```

### 2. Subqueries

**Non-correlated subquery:** Executes independently of the outer query. Its result is used by the outer query.

```sql
SELECT name, salary
FROM Employee
WHERE salary > (SELECT AVG(salary) FROM Employee);
```

**Correlated subquery:** Refers to a column from the outer query and is logically evaluated for each outer row.

```sql
SELECT e.name, e.salary, e.dept_id
FROM Employee e
WHERE e.salary > (
  SELECT AVG(e2.salary)
  FROM Employee e2
  WHERE e2.dept_id = e.dept_id
);
```

### 3. Summary
- Joins combine data from tables.
- A non-correlated subquery is independent of the outer query.
- A correlated subquery refers to the current outer row.

## Q4. Explain 1NF, 2NF, 3NF and BCNF with an example and decomposition.

### 1. First Normal Form (1NF)
A table is in 1NF when every cell contains a single atomic value and there are no repeating groups.

**Not in 1NF:**

| StudentID | Name | Phone |
|---|---|---|
| 1 | Ravi | 111, 222 |

**Convert to 1NF:**

| StudentID | Name | Phone |
|---|---|---|
| 1 | Ravi | 111 |
| 1 | Ravi | 222 |

### 2. Second Normal Form (2NF)
A relation is in 2NF if it is in 1NF and every non-prime attribute is fully dependent on every candidate key; there is no partial dependency.

Consider `Enrollment(StudentID, CourseID, StudentName, CourseName, Grade)` with key `(StudentID, CourseID)`.

Dependencies:
- `StudentID → StudentName`
- `CourseID → CourseName`
- `(StudentID, CourseID) → Grade`

StudentName and CourseName depend on only part of the composite key. Decompose:

```text
Student(StudentID, StudentName)
Course(CourseID, CourseName)
Enrollment(StudentID, CourseID, Grade)
```

### 3. Third Normal Form (3NF)
A relation is in 3NF if it is in 2NF and has no prohibited transitive dependency. Formally, for every non-trivial FD X → A, X is a super key or A is prime.

Example: `Employee(EmpID, EmpName, DeptID, DeptName)`

- `EmpID → EmpName, DeptID`
- `DeptID → DeptName`

Therefore `EmpID → DeptID → DeptName` is transitive. Decompose:

```text
Employee(EmpID, EmpName, DeptID)
Department(DeptID, DeptName)
```

### 4. Boyce–Codd Normal Form (BCNF)
A relation is in BCNF if, for every non-trivial FD `X → Y`, X is a super key.

BCNF is stricter than 3NF. A 3NF relation may allow a dependency whose determinant is not a super key when the dependent attribute is prime; BCNF does not allow this exception.

### Normalization flow

```text
Unnormalized relation
        |
        v
       1NF
  Atomic values
        |
        v
       2NF
 Remove partial dependencies
        |
        v
       3NF
 Remove transitive dependencies
        |
        v
      BCNF
 Every determinant is a super key
```

**Benefits:** Reduces redundancy and insertion, deletion and update anomalies.

## Q5. Explain functional dependencies and attribute closure. Find the candidate key of R(A,B,C,D), with A→B, B→C, C→D. Explain anomalies.

### 1. Functional dependency
A functional dependency (FD) `X → Y` means that if two rows have the same value of attribute set X, they must have the same value of attribute set Y.

Example: `StudentID → StudentName`.

### 2. Attribute closure
The closure of X, written `X+`, is the set of all attributes functionally determined by X using the given FDs.

### 3. Candidate key calculation

Given:
- A → B
- B → C
- C → D

Find A+:

```text
Start: A+ = {A}
A → B: A+ = {A, B}
B → C: A+ = {A, B, C}
C → D: A+ = {A, B, C, D}
```

Therefore `A+` contains every attribute of R, so A is a super key. Since A is a single attribute and no proper subset of A exists, **A is a candidate key**.

B, C and D cannot determine A, so they cannot be candidate keys.

### 4. Data anomalies
1. **Insertion anomaly:** A department cannot be stored until an employee is assigned to it, if both facts are forced into one table.
2. **Update anomaly:** The same department name appears in many rows; changing only some rows creates inconsistent data.
3. **Deletion anomaly:** Deleting the last employee of a department may accidentally delete the only stored department information.

**Conclusion:** Functional dependencies help identify keys and guide normalization to reduce anomalies.

## Q6. Explain ACID properties with a bank money-transfer example.

A transaction is a logical unit of work. ACID properties ensure reliable transaction processing.

Suppose ₹1,000 is transferred from Account A to Account B.

```sql
BEGIN;

UPDATE Account
SET balance = balance - 1000
WHERE account_id = 'A';

UPDATE Account
SET balance = balance + 1000
WHERE account_id = 'B';

COMMIT;
```

### 1. Atomicity
Both debit and credit must occur together. If the credit operation fails, the debit must be rolled back. The transaction is all-or-nothing.

### 2. Consistency
The transaction must preserve database rules. For example, the total money across the two accounts remains unchanged, and account constraints must remain valid.

### 3. Isolation
If other transactions run at the same time, they should not observe an invalid intermediate state, such as the debit occurring without the credit.

### 4. Durability
After COMMIT succeeds, the transfer remains recorded even if the database or server restarts.

### ACID summary

```text
             TRANSACTION
                  |
      +-----------+-----------+
      |           |           |
  Atomicity   Consistency  Isolation
      |           |           |
  All or none  Valid state  Safe concurrency
                  |
              Durability
                  |
          Committed data persists
```

**Conclusion:** ACID properties protect correctness and reliability in banking and other critical systems.

## Q7. Explain transaction states with a state diagram. Describe concurrency problems.

### 1. Transaction states

1. **Active:** Transaction is executing read/write operations.
2. **Partially committed:** Final statement has executed, but commit is not yet fully confirmed.
3. **Committed:** Transaction completed successfully and changes are durable.
4. **Failed:** Transaction cannot continue because of an error or failure.
5. **Aborted:** Its effects are rolled back.
6. **Terminated:** Transaction leaves the system.

### 2. State diagram

```text
             +---------+
             |  Active |
             +---------+
               |     |
       last statement  error/failure
               |     v
               v  +--------+
       +----------------+  | Failed |
       | Partially      |  +--------+
       | committed      |      |
       +----------------+      | rollback
               |               v
          commit succeeds  +---------+
               |           | Aborted |
               v           +---------+
         +-----------+          |
         | Committed |          v
         +-----------+     +-----------+
               |           | Terminated|
               v           +-----------+
         +-----------+
         |Terminated |
         +-----------+
```

### 3. Concurrency problems

**(a) Lost update:** Two transactions read the same value and both update it. The later write overwrites the earlier update.

**(b) Dirty read:** A transaction reads data written by another transaction that has not committed. If the writer rolls back, the reader has used invalid data.

**(c) Non-repeatable read:** A transaction reads the same row twice and gets different values because another transaction updated and committed the row between the reads.

**(d) Phantom read:** Repeating a range query returns a different set of rows because another transaction inserted or deleted rows matching the condition.

**Conclusion:** Concurrency control, locks and suitable isolation levels help prevent these problems.

## Q8. Explain partitioning (horizontal and vertical; range, list and hash) with a PostgreSQL declarative partitioning example.

### 1. Definition
**Partitioning** divides a large table into smaller, logically related pieces called partitions. The user can query the parent table while PostgreSQL accesses relevant partitions.

### 2. Main forms

- **Horizontal partitioning:** Divides rows among partitions. Each partition has the same columns but stores different rows.
- **Vertical partitioning:** Divides columns into separate tables or storage structures, commonly keeping frequently used columns together and less-used columns separately.

### 3. Declarative partitioning methods
1. **Range:** Based on value ranges, such as dates or numeric intervals.
2. **List:** Based on a list of discrete values, such as region names.
3. **Hash:** Based on a hash of the partition key to distribute rows.

### 4. PostgreSQL range-partitioning example

```sql
CREATE TABLE orders (
  order_id   BIGINT,
  order_date DATE NOT NULL,
  amount     NUMERIC(10,2)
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

### 5. Working diagram

```text
              ORDERS (Parent Table)
                       |
          Partition key: order_date
                       |
          +------------+------------+
          |            |            |
       Q1 2026      Q2 2026      Q3 2026
      Jan–Mar       Apr–Jun       Jul–Sep
```

**Advantages:** Easier maintenance of large tables, partition pruning and faster management of time-based data.  
**Note:** Partition boundaries must be designed carefully; queries that do not filter on the partition key may need to examine many partitions.

## Q9. Explain advanced PostgreSQL features: JSONB, arrays, CTEs, window functions and extensions, with examples.

### 1. JSONB
JSONB stores JSON documents in a decomposed binary format. It supports efficient processing and indexing.

```sql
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
PostgreSQL supports array columns for storing multiple values of the same data type.

```sql
CREATE TABLE courses (
  course_id INT,
  tags TEXT[]
);

INSERT INTO courses
VALUES (1, ARRAY['SQL', 'DBMS', 'PostgreSQL']);

SELECT * FROM courses
WHERE 'DBMS' = ANY(tags);
```

### 3. Common Table Expressions (CTEs)
A CTE is a named temporary result defined using `WITH`. It improves query readability and can be recursive.

```sql
WITH high_salary AS (
  SELECT * FROM Employee
  WHERE salary > 50000
)
SELECT name, salary
FROM high_salary;
```

### 4. Window functions
Window functions calculate values across related rows without combining them into one result row per group.

```sql
SELECT name, dept_id, salary,
       RANK() OVER (
         PARTITION BY dept_id
         ORDER BY salary DESC
       ) AS salary_rank
FROM Employee;
```

### 5. Extensions
Extensions add functionality to PostgreSQL. For example, `pg_trgm` provides trigram-based similarity and index support for text searching.

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;

CREATE INDEX employee_name_trgm_idx
ON Employee USING GIN (name gin_trgm_ops);
```

### Summary
JSONB handles semi-structured data; arrays store collections; CTEs organize complex queries; window functions perform calculations across related rows; extensions add specialized capabilities.

## Q10. Explain microservices architecture with components. Compare it with monolithic architecture.

### 1. Definition
Microservices architecture divides an application into small, independent services. Each service implements a specific business capability and communicates through APIs or messages.

### 2. Components

1. **Services:** Independent units such as User, Product, Order and Payment services.
2. **API Gateway:** Single entry point that routes client requests and may handle authentication, rate limiting and response aggregation.
3. **Service Registry:** Keeps information about available service instances and their network locations, supporting service discovery.
4. **Message Broker:** Enables asynchronous communication by passing messages between services.

### 3. Architecture diagram

```text
                 +----------------+
                 |    Clients     |
                 +----------------+
                         |
                         v
                 +----------------+
                 |  API Gateway   |
                 +----------------+
                    |    |    |
          +---------+    |    +----------+
          v              v               v
     +---------+    +---------+     +---------+
     |  User   |    |  Order  |     | Product |
     | Service |    | Service |     | Service |
     +---------+    +---------+     +---------+
          \              |              /
           \             v             /
            +-------------------------+
            |      Message Broker     |
            +-------------------------+
                         |
                  +-------------+
                  | Service     |
                  | Registry    |
                  +-------------+
```

### 4. Monolithic vs microservices

| Monolithic | Microservices |
|---|---|
| One deployable application. | Multiple independently deployable services. |
| Usually one main codebase and release unit. | Separate service codebases or modules and release cycles. |
| Scaling often affects the whole application. | Services can be scaled independently. |
| Simpler deployment initially. | Requires service discovery, monitoring and distributed-system management. |
| A failure can affect the whole application. | Faults may be isolated, but network and service failures must be handled. |

### 5. Advantages and challenges
**Advantages:** Independent deployment, technology flexibility, targeted scaling and clearer service ownership.  
**Challenges:** Network latency, distributed transactions, monitoring complexity, security and data consistency.

**Conclusion:** Microservices suit complex applications that need independent development and scaling; monoliths can be simpler for smaller applications.

## Q13. For R(A,B,C,D,E), FDs A→B, B→C and CD→E, find candidate key, highest normal form and decompose up to 3NF.

### 1. Given
Relation: `R(A, B, C, D, E)`  
FDs:
- A → B
- B → C
- CD → E

### 2. Find candidate key using closure

Calculate `(AD)+`:

```text
Start:       (AD)+ = {A, D}
A → B:       {A, B, D}
B → C:       {A, B, C, D}
CD → E:      {A, B, C, D, E}
```

Thus `(AD)+` contains all attributes, so AD is a super key.

To check minimality:
- A+ = {A, B, C}; does not contain D or E.
- D+ = {D}; does not contain the other attributes.

Neither A nor D alone is a key. Therefore **AD is a candidate key**.

### 3. Highest normal form
- The relation is in 1NF, assuming all values are atomic.
- `A → B` is a partial dependency because A is a proper subset of candidate key AD and B is non-prime.
- Therefore, the relation violates 2NF.
- **Highest normal form: 1NF** (assuming no other candidate keys or additional FDs).

### 4. 3NF decomposition
A standard dependency-preserving 3NF synthesis gives:

```text
R1(A, B)
R2(B, C)
R3(C, D, E)
R4(A, D)
```

Check:
- R1 preserves A → B.
- R2 preserves B → C.
- R3 preserves CD → E.
- R4 contains candidate key AD, ensuring a key relation is included.

Each relation is in 3NF; in fact, each listed relation is also in BCNF under the projected dependencies.

### 5. Decomposition diagram

```text
             R(A,B,C,D,E)
                   |
          3NF decomposition
                   |
       +-----------+-----------+
       |           |           |
     R1(A,B)     R2(B,C)     R3(C,D,E)
                   |
                R4(A,D)
```

**Conclusion:** Candidate key is AD; the original relation is in 1NF and the above decomposition produces a dependency-preserving, lossless 3NF design.

## Q15. Explain steps of query processing with a neat diagram.

### 1. Definition
Query processing is the sequence of activities performed by a DBMS to convert an SQL statement into an efficient execution plan and return its result.

### 2. Steps

1. **Parsing and validation:** Checks syntax, relation and attribute names, data types and user permissions.
2. **Translation:** Converts the SQL statement into an internal representation, such as a relational-algebra expression or query tree.
3. **Query optimization:** Examines alternative plans and estimates their costs. It selects access paths, join order and join algorithms.
4. **Execution:** The query execution engine runs the selected plan, accesses data and returns the result.

### 3. Diagram

```text
       SQL Query from User
                |
                v
       +------------------+
       | Parser/Validator |
       +------------------+
                |
                v
       +------------------+
       | Query Translator |
       +------------------+
                |
                v
       +------------------+
       | Query Optimizer  |
       +------------------+
                |
          Best Plan
                |
                v
       +------------------+
       | Execution Engine |
       +------------------+
                |
                v
          Query Result
```

### 4. Example
For `SELECT * FROM Employee WHERE emp_id = 10;`, the optimizer may choose an index scan if a suitable index exists and is estimated to be cheaper than a full table scan.

**Conclusion:** Query processing converts SQL into results, while optimization aims to reduce execution cost.

## Q16. SQL queries for Student and Course.

**Given:**
- `Student(student_id, name, marks, course_id)`
- `Course(course_id, course_name)`

### (a) Display each student with course name

```sql
SELECT s.student_id, s.name, c.course_name
FROM Student s
INNER JOIN Course c
  ON s.course_id = c.course_id;
```

### (b) Find students scoring above the average marks

```sql
SELECT student_id, name, marks
FROM Student
WHERE marks > (SELECT AVG(marks) FROM Student);
```

The inner query calculates the overall average; the outer query returns students whose marks exceed it.

### (c) Find the topper of each course using a correlated subquery

```sql
SELECT s.student_id, s.name, s.course_id, s.marks
FROM Student s
WHERE s.marks = (
  SELECT MAX(s2.marks)
  FROM Student s2
  WHERE s2.course_id = s.course_id
);
```

This returns all tied toppers. The inner query uses the outer row's `course_id`, so it is correlated.

### (d) Count students in each course

```sql
SELECT c.course_id, c.course_name,
       COUNT(s.student_id) AS total_students
FROM Course c
LEFT JOIN Student s
  ON c.course_id = s.course_id
GROUP BY c.course_id, c.course_name;
```

LEFT JOIN includes courses with zero students.

### (e) List courses with no students

```sql
SELECT c.course_id, c.course_name
FROM Course c
LEFT JOIN Student s
  ON c.course_id = s.course_id
WHERE s.student_id IS NULL;
```

## Q19. Explain database clustering. Compare active-active and active-passive clusters, and describe failover.

### 1. Definition
Database clustering connects multiple database nodes to improve availability, reliability and, in some architectures, performance.

### 2. Types

**Active-active cluster:**
- Multiple nodes actively serve requests.
- Workload can be distributed across nodes.
- Offers high capacity, but requires careful coordination and consistency management.

**Active-passive cluster:**
- One node actively handles database requests.
- One or more standby nodes remain ready to take over.
- Easier to reason about, but standby capacity may be underused until failover.

### 3. Comparison

| Active-active | Active-passive |
|---|---|
| Multiple nodes serve traffic. | Primary serves traffic; standby waits or serves limited roles. |
| Can distribute workload. | Commonly focused on availability and recovery. |
| Coordination can be complex. | Often simpler operationally. |
| Failures require rerouting and consistency handling. | Standby is promoted after primary failure. |

### 4. Failover
**Failover** is the process of switching database service from a failed node to a healthy node.

```text
       Normal operation
       +-------------+
       | Primary DB  |
       +-------------+
              |
        Replication
              v
       +-------------+
       | Standby DB  |
       +-------------+

       Primary failure
              |
              v
       +-------------+
       | Promote     |
       | Standby     |
       +-------------+
              |
              v
       Application reconnects
```

### 5. Important supporting concepts
- **Replication:** Copies data from one node to another.
- **Load balancing:** Distributes eligible requests across nodes.
- **Health monitoring:** Detects unavailable or unhealthy nodes.
- **Failover:** Moves service to a healthy node.

**Example:** A retail website uses a primary database and a replicated standby. If the primary becomes unavailable, the standby can be promoted to restore service.

## Q20. Explain sharding strategies (range, hash and directory-based) with advantages and challenges.

### 1. Definition
**Sharding** is horizontal data distribution in which records are divided among multiple independent database servers called shards.

### 2. Strategies

**(a) Range-based sharding**
- Records are assigned according to key ranges.
- Example: customer IDs 1–100,000 on Shard 1 and 100,001–200,000 on Shard 2.
- Advantage: Range queries can be routed to relevant shards.
- Challenge: Uneven ranges or growth can create hot spots.

**(b) Hash-based sharding**
- A hash function is applied to the shard key to choose a shard.
- Example: `hash(customer_id) % 4`.
- Advantage: Often distributes records evenly.
- Challenge: Range queries are difficult to target, and changing shard count can require data redistribution.

**(c) Directory-based sharding**
- A lookup directory maps each key or key range to a shard.
- Advantage: Flexible placement and rebalancing.
- Challenge: Directory availability, consistency and lookup overhead must be managed.

### 3. Diagram

```text
                 Incoming Record
                        |
                    Shard Key
                        |
             +----------+----------+
             |          |          |
           Range      Hash     Directory
             |          |          |
             v          v          v
          Shard 1    Shard 2    Lookup Map
                                  |
                            Select a shard
```

### 4. Advantages
1. Supports horizontal scaling.
2. Distributes storage and workload.
3. Can improve throughput for well-routed queries.
4. Allows capacity to grow by adding shards.

### 5. Challenges
1. Cross-shard joins and transactions are difficult.
2. Uneven distribution can create hot shards.
3. Rebalancing and resharding require planning.
4. Monitoring, backups and recovery become more complex.

**Conclusion:** Select a shard key and strategy based on query patterns, data distribution and expected growth.

## Q21. Employees SQL queries and query optimization.

Table: `Employees(employee_id, employee_name, department_id, salary)`.

### (a) Retrieve employees whose salary is greater than 30,000

```sql
SELECT employee_id, employee_name, department_id, salary
FROM Employees
WHERE salary > 30000;
```

### (b) Display employees department-wise in descending order of salary

```sql
SELECT employee_id, employee_name, department_id, salary
FROM Employees
ORDER BY department_id ASC, salary DESC;
```

This groups the display order by department ID and sorts salaries from highest to lowest within each department.

### (c) How query optimization improves execution

1. **Indexes:** An index on `salary` may help the first query when the condition is selective.
2. **Statistics:** The optimizer uses table and column statistics to estimate how many rows match.
3. **Avoid unnecessary columns:** Selecting only required columns can reduce I/O and data transfer.
4. **Sorting cost:** The second query may require sorting. An index such as `(department_id, salary DESC)` may help some workloads, depending on the plan and data.
5. **Execution plan:** Use `EXPLAIN` to inspect the chosen plan and `EXPLAIN ANALYZE` to execute the query and measure actual performance.

Example:

```sql
CREATE INDEX idx_employees_salary
ON Employees(salary);

EXPLAIN ANALYZE
SELECT employee_id, employee_name, department_id, salary
FROM Employees
WHERE salary > 30000;
```

**Conclusion:** Query optimization reduces unnecessary scanning, sorting and resource usage. Indexes should be selected based on real query patterns because they also add storage and write overhead.

## Q22. Explain PostgreSQL constraints with SQL examples and their importance.

### 1. Definition
A **constraint** is a rule applied to a table or column to ensure that only valid data is stored.

### 2. Types of constraints

**(a) PRIMARY KEY:** Uniquely identifies each row and cannot contain NULL.

```sql
CREATE TABLE Student (
  student_id INT PRIMARY KEY,
  name TEXT
);
```

**(b) FOREIGN KEY:** Ensures that a value refers to an existing key in the referenced table, subject to the configured referential action.

```sql
CREATE TABLE Enrollment (
  enrollment_id INT PRIMARY KEY,
  student_id INT REFERENCES Student(student_id)
);
```

**(c) UNIQUE:** Prevents duplicate values in the constrained column or column combination. PostgreSQL normally allows multiple NULLs under a standard UNIQUE constraint.

```sql
CREATE TABLE Users (
  user_id INT PRIMARY KEY,
  email TEXT UNIQUE
);
```

**(d) NOT NULL:** Prevents a column from containing NULL.

```sql
CREATE TABLE Department (
  dept_id INT PRIMARY KEY,
  dept_name TEXT NOT NULL
);
```

**(e) CHECK:** Requires a Boolean condition to be true or unknown for a row; a false result violates the constraint.

```sql
CREATE TABLE Product (
  product_id INT PRIMARY KEY,
  price NUMERIC(10,2) CHECK (price >= 0)
);
```

### 3. Importance
1. Maintains data accuracy and consistency.
2. Prevents invalid or duplicate records.
3. Enforces relationships between tables.
4. Moves data validation into the database, protecting it from errors in different applications.

**Conclusion:** Constraints enforce business rules and maintain database integrity.

## Q25. Department average salary and correlated subquery.

Assume table: `Employees(employee_id, employee_name, department_id, salary)`.

### (a) Calculate average salary of each department

```sql
SELECT department_id,
       AVG(salary) AS average_salary
FROM Employees
GROUP BY department_id;
```

**Explanation:** GROUP BY forms one group for each department, and AVG calculates the average salary in each group.

### (b) Retrieve employees whose salary is greater than their department's average

```sql
SELECT e.employee_id, e.employee_name,
       e.department_id, e.salary
FROM Employees e
WHERE e.salary > (
  SELECT AVG(e2.salary)
  FROM Employees e2
  WHERE e2.department_id = e.department_id
);
```

### (c) Explain correlated subquery
1. The outer query takes an employee row `e`.
2. The inner query calculates the average salary for the department of that employee.
3. The condition `e2.department_id = e.department_id` refers to the outer query.
4. The outer query returns the employee only if their salary is greater than that department's average.

**Flow:**

```text
        Outer employee row
                |
                v
      Read its department_id
                |
                v
       Inner query calculates
       that department's AVG
                |
                v
      Compare employee salary
         with department AVG
                |
          +-----+-----+
          |           |
        Greater     Not greater
          |           |
       Return       Exclude
       employee     employee
```

**Conclusion:** A correlated subquery is useful when each row must be compared with an aggregate or result calculated for its related group.

---

# QUICK REVISION – IMPORTANT DIAGRAMS AND DEFINITIONS

## Query processing flow

```text
SQL → Parsing → Translation → Optimization → Execution → Result
```

## Transaction state flow

```text
Active → Partially Committed → Committed → Terminated
   |
 Failure
   v
Failed → Rollback → Aborted → Terminated
```

## Normalization sequence

```text
1NF → 2NF → 3NF → BCNF
```

## Microservices request flow

```text
Client → API Gateway → Service → Database/Message Broker → Response
```

## Partitioning vs sharding

```text
Partitioning: One logical table → smaller partitions
Sharding:     Dataset → multiple database nodes
```

## High-value definitions to memorize

- **Primary key:** Minimal selected key used to uniquely identify each row.
- **Foreign key:** Attribute(s) referencing a key in another or the same table.
- **Functional dependency:** X → Y means X uniquely determines Y.
- **Candidate key:** Minimal super key.
- **Normalization:** Organizing relations to reduce redundancy and anomalies.
- **Transaction:** A logical unit of database work.
- **Deadlock:** A circular waiting condition among transactions.
- **Index:** Auxiliary data structure used to speed up data retrieval.
- **Partitioning:** Dividing a table into smaller logical pieces.
- **Sharding:** Distributing horizontal data subsets across database nodes.
- **Query optimization:** Choosing a low-cost execution plan.
- **API gateway:** Entry point that routes client requests to microservices.

---

# EXAM PRESENTATION CHECKLIST

For every 3-mark answer:
- Write the definition in the first sentence.
- Add at least three precise points or a comparison table.
- Add a short SQL/example when relevant.

For every 6-mark answer:
- Start with a definition.
- Use numbered headings and short explanations.
- Draw and label the relevant diagram.
- Include correct SQL syntax where asked.
- Explain the example and finish with a one-line conclusion.

**SQL exam reminders (PostgreSQL):**
- Use `HAVING` to filter aggregate groups.
- Use `COUNT(child.id)` rather than `COUNT(*)` with a LEFT JOIN when counting matching child rows.
- Use `IS NULL`, not `= NULL`.
- Use `ORDER BY` to guarantee result ordering.
- `EXPLAIN ANALYZE` actually executes the statement; use care with statements that modify data.
- A second-highest salary query should clarify whether the question means the second-highest distinct value.
