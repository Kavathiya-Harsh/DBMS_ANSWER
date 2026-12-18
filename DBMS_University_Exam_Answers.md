# DBMS — University Examination Answer Sheet

> **Complete study resource • 40 three-mark questions • 26 six-mark questions • SQL examples • ER diagrams • flowcharts • comparison tables**
>
> **Study method:** Read the definition, understand the example, redraw the diagram by hand, then practise writing the answer without looking. SQL examples use PostgreSQL-style syntax unless stated otherwise.

> **Question-bank note:** The supplied heading says **25 six-mark questions**, but the list contains **26 numbered questions**. This guide answers all 26 questions so that none are omitted.

---

## Contents

- [Section B — 3-Mark Questions](#section-b--3-mark-questions)
- [Section C — 6-Mark Questions](#section-c--6-mark-questions)
- [Final Revision Kit](#final-revision-kit)

---

# Section B — 3-Mark Questions

## Q1. Define entity, attribute and relationship in the ER model. **[3 marks]**

**Answer:** The **Entity–Relationship (ER) model** represents real-world objects and the associations between them in a database.

1. **Entity:** A distinguishable real-world object about which data is stored. Example: `Student`, `Employee` or `Patient`.
2. **Attribute:** A property that describes an entity. Example: a Student has `student_id`, `name` and `email`.
3. **Relationship:** An association between two or more entities. Example: a Student **enrols in** a Course.

**Mini ER diagram:**

<p align="center">
  <img src="images/diagram_01_secB_q1.png" alt="SECB Q1 Diagram - Define entity, attribute and relationship in the ER model." width="220" />
</p>

**Common ER notations:** Entity = rectangle; attribute = oval; relationship = diamond; key attribute = underlined attribute; weak entity = double rectangle.

---

## Q2. Differentiate between a strong entity and a weak entity. **[3 marks]**

**Answer:** A **strong entity** has its own primary key and can be identified independently. A **weak entity** cannot be uniquely identified by its own attributes alone; it depends on an owner (strong) entity.

| Basis | Strong entity | Weak entity |
|---|---|---|
| Key | Has its own primary key | Has a partial key; uses owner's key too |
| Existence | Can exist independently | Existence depends on owner entity |
| ER notation | Single rectangle | Double rectangle |
| Relationship | Ordinary relationship | Identifying relationship, usually double diamond |
| Example | `Book(ISBN, title)` | `BookCopy(ISBN, copy_no)` |

For example, a book copy can be identified by the combination `(ISBN, copy_no)`, where `ISBN` refers to its owner Book.

---

## Q3. Differentiate between DELETE, TRUNCATE and DROP. **[3 marks]**

**Answer:** These SQL commands differ in what they remove from a table.

| Command | Operation | `WHERE` allowed? | Table structure remains? |
|---|---|---:|---:|
| `DELETE` | Removes selected rows or all rows | Yes | Yes |
| `TRUNCATE` | Quickly removes all rows from a table | No | Yes |
| `DROP` | Removes the table object itself | No | No |

```sql
DELETE FROM Employee WHERE dept_id = 10;
TRUNCATE TABLE Employee;
DROP TABLE Employee;
```

**PostgreSQL note:** `TRUNCATE` is transactional in PostgreSQL and can be rolled back inside a transaction. It also takes a strong table lock. `DELETE` removes rows individually and can fire row-level delete triggers; `TRUNCATE` does not fire row-level delete triggers.

---

## Q4. Differentiate between the WHERE and HAVING clauses. **[3 marks]**

**Answer:** `WHERE` filters individual rows before grouping, whereas `HAVING` filters groups after `GROUP BY`.

| `WHERE` | `HAVING` |
|---|---|
| Filters rows | Filters grouped results |
| Applied before grouping | Applied after grouping |
| Usually tests row-level values | Commonly tests aggregate results |
| Cannot use an aggregate in its condition at the same query level | Can use aggregates such as `COUNT()` and `AVG()` |

```sql
SELECT dept_id, AVG(salary) AS avg_salary
FROM Employee
WHERE salary > 20000
GROUP BY dept_id
HAVING AVG(salary) > 40000;
```

Here, `WHERE` removes employees earning 20,000 or less; `HAVING` retains only departments whose remaining average salary is above 40,000.

---

## Q5. Differentiate between INNER JOIN and LEFT JOIN. **[3 marks]**

**Answer:** A join combines rows from related tables.

| INNER JOIN | LEFT JOIN |
|---|---|
| Returns only rows with matching values in both tables | Returns every row from the left table and matching rows from the right table |
| Unmatched rows are excluded | Unmatched right-side columns are `NULL` |
| Useful when a match is required | Useful when unmatched left-side records must also be shown |

```sql
-- Only employees having a matching department
SELECT e.name, d.dept_name
FROM Employee e
INNER JOIN Department d ON d.dept_id = e.dept_id;

-- All employees, including employees without a department match
SELECT e.name, d.dept_name
FROM Employee e
LEFT JOIN Department d ON d.dept_id = e.dept_id;
```

---

## Q6. What is normalization? Why is it needed? **[3 marks]**

**Answer:** **Normalization** is the process of organizing relational tables to reduce unnecessary data duplication and avoid data anomalies.

It is needed to:
1. Reduce **data redundancy** (repeated storage of the same fact).
2. Prevent **insertion, update and deletion anomalies**.
3. Improve data consistency and make dependencies clearer.
4. Organize data into suitable relations using normal forms such as 1NF, 2NF, 3NF and BCNF.

**Simple idea:** Store department information once in a `Department` table and refer to it through `dept_id`, rather than repeating the department name in every employee row.

---

## Q7. Define 2NF and 3NF. **[3 marks]**

**Answer:**

- **Second Normal Form (2NF):** A relation is in 1NF and every non-prime attribute is fully functionally dependent on every candidate key. In particular, no non-prime attribute may depend on only a proper subset of a composite candidate key.
- **Third Normal Form (3NF):** A relation is in 2NF and, for every non-trivial functional dependency `X → A`, either `X` is a super key or `A` is a prime attribute.

**Difference:** 2NF removes partial dependencies on part of a candidate key; 3NF additionally controls transitive dependencies of non-prime attributes.

---

## Q8. What is a functional dependency? Give an example. **[3 marks]**

**Answer:** A **functional dependency (FD)** `X → Y` holds in a relation when each value of attribute set `X` determines exactly one value of attribute set `Y`.

Example: In `Student(student_id, name, email)`, if each student ID identifies one student, then:

```text
student_id → name, email
```

If two rows have the same `student_id`, they must have the same `name` and `email`. The determinant is `student_id`; the dependent attributes are `name` and `email`.

---

## Q9. Define the ACID properties. **[3 marks]**

**Answer:** **ACID** properties ensure reliable transaction processing.

1. **Atomicity:** A transaction happens completely or not at all.
2. **Consistency:** A committed transaction preserves database rules and constraints.
3. **Isolation:** Concurrent transactions behave as if their operations were appropriately isolated.
4. **Durability:** Once committed, changes survive failures according to the database's durability guarantees.

Example: In a bank transfer, money must not be deducted from one account unless the corresponding credit is completed successfully.

---

## Q10. What is an index? Differentiate between clustered and non-clustered indexes. **[3 marks]**

**Answer:** An **index** is an auxiliary data structure that helps the DBMS find rows faster, generally at the cost of extra storage and write work.

| Clustered organization/index (general concept) | Non-clustered index |
|---|---|
| Data rows are stored or organized in the order of the clustering key | Separate index structure stores key values and row locators/references |
| A table generally has one physical row order at a time | A table can have multiple separate indexes |
| Can help range scans in the clustered order | Can support searches on other columns |

**PostgreSQL clarification:** PostgreSQL does not maintain a continuously clustered index in the same way as some other DBMSs. `CLUSTER table USING index` physically reorders the table once using an index; later writes do not automatically preserve that order. PostgreSQL indexes are separate from the table's heap storage.

---

## Q11. State two disadvantages of creating too many indexes. **[3 marks]**

**Answer:** Too many indexes can harm database performance in the following ways:

1. **Extra storage:** Every index requires disk space and memory/cache resources.
2. **Slower writes:** `INSERT`, `UPDATE` and `DELETE` operations may need to update several indexes.
3. **Maintenance overhead:** Indexes require vacuuming, analysis and occasional rebuilding or reorganization.
4. **Planner overhead:** More indexes can increase planning choices, while unused indexes provide little benefit.

Indexes should be created for frequently queried and selective access patterns, then verified using query plans and workload measurements.

---

## Q12. Explain COMMIT, ROLLBACK and SAVEPOINT. **[3 marks]**

**Answer:** These commands control transaction changes.

- **COMMIT:** Permanently makes the transaction's changes visible as committed database changes.
- **ROLLBACK:** Cancels uncommitted changes in the current transaction.
- **SAVEPOINT:** Marks a position within a transaction so that part of the work can be rolled back without cancelling the entire transaction.

```sql
BEGIN;
UPDATE Account SET balance = balance - 500 WHERE account_id = 1;
SAVEPOINT after_debit;
UPDATE Account SET balance = balance + 500 WHERE account_id = 2;
-- If a later step fails, use: ROLLBACK TO SAVEPOINT after_debit;
COMMIT;
```

---

## Q13. What is a transaction? Name its states. **[3 marks]**

**Answer:** A **transaction** is a logical unit of database work containing one or more operations that should be treated as a single unit.

Common transaction states are:

1. **Active** — transaction is executing.
2. **Partially committed** — final statement has executed, but commit is not yet fully completed.
3. **Committed** — transaction completed successfully.
4. **Failed** — transaction cannot proceed.
5. **Aborted** — its effects are rolled back.
6. **Terminated** — transaction leaves the system.

**State idea:** `Active → Partially committed → Committed`; on error, `Active → Failed → Aborted`.

---

## Q14. What is database clustering? **[3 marks]**

**Answer:** **Database clustering** is an architecture in which multiple database servers or nodes work together to provide higher availability, scalability, load distribution or fault tolerance.

- **Replication** keeps copies of data on more than one node.
- **Load balancing** distributes eligible read or request traffic.
- **Failover** moves service to a healthy node when the current primary or active node fails.

Example: An online shopping system may use a primary database and a standby replica so that service can recover after a server failure.

**Terminology note:** A PostgreSQL “database cluster” can also mean the collection of databases managed by one PostgreSQL server instance/data directory. The question here uses clustering in the high-availability/distributed-systems sense.

---

## Q15. Differentiate between partitioning and sharding. **[3 marks]**

**Answer:** Both divide data into smaller pieces, but they differ in placement and distribution.

| Partitioning | Sharding |
|---|---|
| Divides one logical table/database into partitions | Distributes data across separate database servers or nodes |
| Often managed within one database instance | Usually involves multiple database instances/nodes |
| Helps manage large tables and query performance | Helps distribute storage and workload horizontally |
| Example: orders split by year | Customers distributed among several database servers |

Sharding is a form of horizontal distribution and often uses partitioning concepts internally.

---

## Q16. What is a shard key? Why is its choice important? **[3 marks]**

**Answer:** A **shard key** is the attribute or combination of attributes used to decide which shard stores a row.

Example: `customer_id` may decide which database shard stores each customer and related data.

Its choice matters because it affects:
1. **Distribution balance:** Avoids one shard receiving most of the data or traffic.
2. **Query routing:** Queries containing the shard key can be sent directly to the relevant shard.
3. **Growth and hotspots:** A poor key can create overloaded shards or require expensive data redistribution.

A good shard key has high cardinality, distributes workload evenly and matches common query patterns.

---

## Q17. Name the types of partitioning (range, list, hash) with one line each. **[3 marks]**

**Answer:**

1. **Range partitioning:** Divides rows according to value ranges, e.g. sales by date or year.
2. **List partitioning:** Divides rows according to a list of discrete values, e.g. region values such as `North`, `South` and `West`.
3. **Hash partitioning:** Applies a hash function to a partition key and distributes rows among a fixed number of partitions.

**Memory chart:** Range = intervals; List = named value groups; Hash = hash buckets.

---

## Q18. What is PostgreSQL? Name two key features. **[3 marks]**

**Answer:** **PostgreSQL** is an open-source, object-relational database management system (ORDBMS) known for SQL support, extensibility and data integrity.

Two key features:
1. **Advanced SQL support:** Joins, CTEs, window functions, views and transactions.
2. **Extensibility and data types:** JSONB, arrays, user-defined types, functions and extensions.

Other strengths include MVCC-based concurrency control, foreign keys, constraints, multiple index methods and point-in-time recovery capabilities.

---

## Q19. State the purpose of VACUUM in PostgreSQL. **[3 marks]**

**Answer:** PostgreSQL uses **MVCC** (Multi-Version Concurrency Control), so updates and deletes can leave old row versions (dead tuples). `VACUUM` makes space occupied by dead tuples reusable and helps maintain database health.

- Reclaims space for reuse inside the table; ordinary `VACUUM` generally does not return all that space to the operating system.
- Updates visibility information and supports transaction ID wraparound protection through vacuum-related maintenance.
- `VACUUM ANALYZE` also updates planner statistics.

```sql
VACUUM Employee;
VACUUM (ANALYZE) Employee;
```

`VACUUM FULL` rewrites the table and can return space to the operating system, but it requires a stronger lock and more work.

---

## Q20. Differentiate between JSON and JSONB in PostgreSQL. **[3 marks]**

**Answer:** PostgreSQL provides `json` and `jsonb` types for storing JSON data.

| JSON | JSONB |
|---|---|
| Stores an exact textual representation of the input JSON | Stores a decomposed binary representation |
| Preserves whitespace, object-key order and duplicate keys in the input representation | Does not preserve whitespace or key order; duplicate keys are reduced to the last value |
| Must be reparsed for many operations | Usually faster for repeated processing and supports indexing well |
| Useful when preserving original input text matters | Usually preferred for querying and indexing JSON data |

```sql
CREATE TABLE EventLog (
  raw_document JSON,
  searchable_document JSONB
);
```

---

## Q21. Name four index types supported by PostgreSQL. **[3 marks]**

**Answer:** PostgreSQL supports several index methods, including:

1. **B-tree:** General-purpose method; supports equality, range comparisons and ordered retrieval.
2. **Hash:** Supports equality comparisons.
3. **GIN (Generalized Inverted Index):** Useful for composite values such as arrays, JSONB and full-text search.
4. **GiST (Generalized Search Tree):** Extensible index method used for geometric, range and other specialized searches.

Other PostgreSQL index methods include **SP-GiST** and **BRIN**.

---

## Q22. State the purpose of EXPLAIN ANALYZE in PostgreSQL. **[3 marks]**

**Answer:** `EXPLAIN ANALYZE` executes a SQL statement and displays the chosen query plan together with actual execution measurements.

It helps a developer:
1. See whether PostgreSQL uses a sequential scan, index scan, join strategy or sort.
2. Compare estimated row counts with actual row counts.
3. Inspect actual time, rows and loop counts to identify bottlenecks.

```sql
EXPLAIN ANALYZE
SELECT * FROM Employee WHERE dept_id = 10;
```

**Caution:** Unlike plain `EXPLAIN`, `EXPLAIN ANALYZE` actually runs the statement. Be careful when analyzing `UPDATE`, `DELETE` or other statements with side effects; use a transaction and roll it back when appropriate.

---

## Q23. Define microservices architecture. **[3 marks]**

**Answer:** **Microservices architecture** structures an application as a collection of small, independently deployable services. Each service owns a focused business capability and communicates with other services through APIs or messages.

Example services in an online store:
- User service — manages accounts.
- Product service — manages product catalogue.
- Order service — manages orders.
- Payment service — processes payments.

Each service can often be developed, deployed and scaled independently, but the architecture adds communication, monitoring and data-consistency complexity.

---

## Q24. What is the role of an API gateway? **[3 marks]**

**Answer:** An **API gateway** is an entry point between clients and backend services in a microservices architecture.

Main roles:
1. Routes each request to the correct service.
2. Can handle cross-cutting concerns such as authentication, rate limiting and request logging.
3. Can aggregate responses or transform requests/responses where required.

**Flow:** `Client → API Gateway → User / Order / Payment service`.

It simplifies client communication but should not become a place for all business logic.

---

## Q25. Give two differences between monolithic and microservices architecture. **[3 marks]**

**Answer:**

| Monolithic architecture | Microservices architecture |
|---|---|
| Application is built and deployed as one main unit | Application consists of separately deployable services |
| Components often share one codebase and runtime | Services can use separate codebases and technologies |
| Scaling commonly scales the whole application | Individual services can be scaled independently |
| Simpler initial deployment, but can become tightly coupled | Greater deployment flexibility, but more operational complexity |

Example: A small college portal may start as a monolith; a large commerce platform may separate order, payment and catalogue services.

---

## Q26. Differentiate between a super key and a candidate key. **[3 marks]**

**Answer:** A **super key** is any set of attributes that uniquely identifies each row. A **candidate key** is a minimal super key, meaning no attribute can be removed without losing uniqueness.

Example: If `student_id` uniquely identifies a student, then `{student_id}` is a candidate key. `{student_id, name}` is a super key but is not minimal, so it is not a candidate key.

| Super key | Candidate key |
|---|---|
| Must uniquely identify rows | Must uniquely identify rows |
| May contain unnecessary attributes | Must be minimal |
| A relation can have many | A relation can have one or more |

---

## Q27. Differentiate between a primary key and a foreign key. **[3 marks]**

**Answer:** A **primary key** uniquely identifies rows in its own table. A **foreign key** refers to a candidate/unique key in another (or the same) table and enforces referential integrity.

| Primary key | Foreign key |
|---|---|
| Identifies a row in its table | References a row in a related table |
| Must be unique and NOT NULL | Values may repeat; NULL is allowed unless prohibited separately |
| One primary key constraint per table (can contain multiple columns) | A table can have multiple foreign keys |

Example: `Department.dept_id` is a primary key; `Employee.dept_id` is a foreign key referencing it.

---

## Q28. What is cardinality in the ER model? Name its types. **[3 marks]**

**Answer:** **Cardinality** describes how many instances of one entity can be associated with instances of another entity in a relationship.

Types:
1. **One-to-one (1:1):** One person has one passport (in a simplified model).
2. **One-to-many (1:N):** One department has many employees.
3. **Many-to-one (N:1):** Many employees belong to one department.
4. **Many-to-many (M:N):** Many students enrol in many courses.

**Diagram:** `Department 1 ─── N Employee`; `Student M ─── N Course`.

---

## Q29. What is a partial dependency? Give an example. **[3 marks]**

**Answer:** A **partial dependency** occurs when a non-prime attribute depends on a proper subset of a composite candidate key.

Example: In `Enrollment(student_id, course_id, student_name, grade)`, assume the key is `(student_id, course_id)`. If:

```text
student_id → student_name
(student_id, course_id) → grade
```

then `student_name` depends only on part of the composite key (`student_id`). This is a partial dependency and violates 2NF (assuming `student_name` is non-prime).

---

## Q30. What is a transitive dependency? Give an example. **[3 marks]**

**Answer:** A **transitive dependency** occurs when a key determines a non-key attribute through another non-key attribute.

Example:

```text
student_id → dept_id
dept_id → dept_name
Therefore: student_id → dept_name (transitively)
```

If `student_id` is the key, storing `dept_name` in the Student table creates a transitive dependency through `dept_id`. Separating Department data can remove this dependency and update anomalies.

---

## Q31. State the condition for BCNF. How does it differ from 3NF? **[3 marks]**

**Answer:** A relation is in **Boyce–Codd Normal Form (BCNF)** if, for every non-trivial functional dependency `X → Y`, `X` is a super key.

**Difference:** 3NF permits a non-super-key determinant in certain cases when the dependent attribute is prime. BCNF does not permit this exception; every determinant of a non-trivial FD must be a super key.

Therefore, BCNF is stricter than 3NF. A relation in BCNF is also in 3NF, but a 3NF relation may not be in BCNF.

---

## Q32. What is a lossless-join decomposition? **[3 marks]**

**Answer:** A decomposition is **lossless** if joining the decomposed relations reconstructs exactly the original relation, without introducing spurious rows or losing valid rows.

For a binary decomposition of `R` into `R1` and `R2`, a standard lossless condition under functional dependencies is that the common attributes functionally determine all attributes of at least one side: `(R1 ∩ R2) → R1` or `(R1 ∩ R2) → R2` in the closure of the FDs.

Example: Decompose `Employee(emp_id, dept_id, dept_name)` into `Employee(emp_id, dept_id)` and `Department(dept_id, dept_name)`, where `dept_id → dept_name`. Joining on `dept_id` reconstructs the original employee-department information without spurious rows, assuming the stated dependency.

---

## Q33. What is dependency preservation in decomposition? **[3 marks]**

**Answer:** A decomposition is **dependency preserving** when all original functional dependencies can be enforced by checking the decomposed relations individually, without needing to join them.

Example: If original dependencies are `A → B` and `B → C`, decomposing into `R1(A,B)` and `R2(B,C)` preserves both dependencies because each can be checked within one relation.

**Why important?** It makes integrity checking simpler and avoids expensive joins for enforcing dependencies.

---

## Q34. List the steps of query processing. **[3 marks]**

**Answer:** The main steps are:

1. **Parsing and validation:** Check SQL syntax, relation names, columns, permissions and types; build an internal representation.
2. **Translation:** Convert the query into a relational-algebra or logical plan.
3. **Optimization:** Compare alternative plans and choose an efficient execution plan.
4. **Execution:** Run the selected plan and return the result.

**Flow:** `SQL query → Parser → Logical plan → Optimizer → Execution engine → Result`.

---

## Q35. What is query optimization? Why is it needed? **[3 marks]**

**Answer:** **Query optimization** is the process of selecting an efficient execution plan from multiple logically equivalent ways of executing a query.

It is needed to:
1. Reduce disk I/O and memory usage.
2. Reduce CPU work and response time.
3. Choose suitable indexes, join orders and join algorithms.

Example: Applying a selective filter before joining large tables can reduce the number of rows processed. PostgreSQL's `EXPLAIN` and `EXPLAIN ANALYZE` help inspect query plans.

---

## Q36. What is a correlated subquery? Give an example. **[3 marks]**

**Answer:** A **correlated subquery** refers to a column from the outer query. Conceptually, its result is evaluated using values from the current outer row.

Example: Find employees earning more than the average salary of their own department.

```sql
SELECT e.employee_id, e.employee_name, e.salary, e.department_id
FROM Employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM Employees e2
    WHERE e2.department_id = e.department_id
);
```

The inner query uses `e.department_id` from the outer query, so it is correlated.

---

## Q37. Differentiate between the IN and EXISTS operators. **[3 marks]**

**Answer:** Both operators test whether a condition is satisfied by values or rows from a subquery.

| `IN` | `EXISTS` |
|---|---|
| Tests whether an expression matches a value in a set | Tests whether the subquery returns at least one row |
| Often used for a list of values | Often used with correlated subqueries |
| `NULL` values in the subquery can affect `NOT IN` results in surprising ways | `NOT EXISTS` is often safer for anti-join checks with nullable values |

```sql
-- IN
SELECT * FROM Employee
WHERE dept_id IN (SELECT dept_id FROM Department);

-- EXISTS
SELECT d.* FROM Department d
WHERE EXISTS (
  SELECT 1 FROM Employee e WHERE e.dept_id = d.dept_id
);
```

The optimizer may transform either form into similar plans; performance depends on data, constraints and the query plan.

---

## Q38. What is a composite index? When is it useful? **[3 marks]**

**Answer:** A **composite index** is an index created on two or more columns.

```sql
CREATE INDEX idx_employee_dept_salary
ON Employees (department_id, salary);
```

It is useful when queries frequently filter, join or sort using the indexed columns together, especially when they use the leading column(s). For a B-tree index on `(department_id, salary)`, queries filtering by `department_id` and then by `salary` can benefit. A query filtering only by `salary` may not benefit as much because `salary` is not the leading column.

Index column order should reflect common predicates and ordering requirements.

---

## Q39. What is a deadlock? State one method to handle it. **[3 marks]**

**Answer:** A **deadlock** occurs when two or more transactions wait indefinitely for locks held by one another, so none can proceed.

Example: Transaction T1 locks row A and requests row B; T2 locks row B and requests row A.

Methods to handle deadlocks:
- **Detection and recovery:** Build/check a wait-for graph; when a cycle is found, abort a victim transaction.
- **Prevention:** Acquire locks in a consistent order or use a timestamp-based prevention scheme.
- **Timeout:** Abort a transaction that waits beyond a configured limit.

PostgreSQL detects deadlocks and aborts one transaction involved in the deadlock.

---

## Q40. Differentiate between a shared lock and an exclusive lock. **[3 marks]**

**Answer:** Locks control concurrent access to data.

| Shared lock (S) | Exclusive lock (X) |
|---|---|
| Used to read data | Used to modify data; also prevents conflicting reads/writes under the lock protocol |
| Multiple transactions may hold compatible shared locks together | Only one transaction can hold the exclusive lock on the same item at a time |
| Conflicts with an exclusive lock | Conflicts with both shared and exclusive locks |

**Compatibility table:**

| Requested / Held | Shared (S) | Exclusive (X) |
|---|---:|---:|
| Shared (S) | Yes | No |
| Exclusive (X) | No | No |

---

# Section C — 6-Mark Questions

## Q1. Explain the components of the ER model with notations. Draw an ER diagram for a Hospital Management System. **[6 marks]**

**Answer:** The **Entity–Relationship model** is a conceptual database-design model that represents entities, their attributes and the relationships among them.

### Components and notations

1. **Entity:** A real-world object, shown by a rectangle. Example: Patient, Doctor.
2. **Weak entity:** Entity dependent on an owner entity, shown by a double rectangle.
3. **Attribute:** Property of an entity, shown by an oval. Key attributes are underlined; multivalued attributes use a double oval; derived attributes use a dashed oval.
4. **Relationship:** Association between entities, shown by a diamond. An identifying relationship for a weak entity is shown by a double diamond.
5. **Cardinality:** Indicates 1:1, 1:N or M:N participation.
6. **Participation:** Total participation is commonly shown by a double line; partial participation by a single line.

### Hospital Management System ER diagram

<p align="center">
  <img src="images/diagram_02_secC_q1.png" alt="SECC Q1 Diagram - Explain the components of the ER model with notations. Draw an ER diagram for a Hospital Management System." width="563" />
</p>

**Relationship explanation:**
- One Patient can book many Appointments; each Appointment is for one Patient.
- One Doctor can attend many Appointments; each Appointment is assigned to one Doctor.
- One Department contains many Doctors; each Doctor belongs to one Department in this simplified design.
- Patient and Room are associated over time through Admission records.

**Hand-drawable version:** Draw rectangles for PATIENT, DOCTOR, DEPARTMENT, APPOINTMENT, ROOM and ADMISSION. Connect them with diamonds labelled `books`, `attends`, `contains`, `receives` and `assigned_to`. Add `1` and `N` near the relationship ends.

**Why this design?** Separating Appointment and Admission records captures repeated visits and hospital stays without storing multiple doctors or admissions in one Patient row.

---

## Q2. For Employee and Department schemas, write the required SQL queries. **[6 marks]**

Given:
```text
Employee(emp_id, name, salary, dept_id)
Department(dept_id, dept_name)
```

### 1. List employees with department names
```sql
SELECT e.emp_id, e.name, d.dept_name
FROM Employee AS e
INNER JOIN Department AS d
    ON d.dept_id = e.dept_id;
```
`INNER JOIN` returns employees whose `dept_id` matches a department.

### 2. Find department-wise average salary
```sql
SELECT d.dept_id, d.dept_name,
       AVG(e.salary) AS average_salary
FROM Department AS d
LEFT JOIN Employee AS e
    ON e.dept_id = d.dept_id
GROUP BY d.dept_id, d.dept_name;
```
The `LEFT JOIN` also keeps departments that currently have no employees; their average is `NULL`.

### 3. Show departments having more than 5 employees
```sql
SELECT d.dept_id, d.dept_name,
       COUNT(e.emp_id) AS employee_count
FROM Department AS d
JOIN Employee AS e
    ON e.dept_id = d.dept_id
GROUP BY d.dept_id, d.dept_name
HAVING COUNT(e.emp_id) > 5;
```
`HAVING` filters groups after aggregation.

### 4. Find the second highest distinct salary
```sql
SELECT MAX(salary) AS second_highest_salary
FROM Employee
WHERE salary < (SELECT MAX(salary) FROM Employee);
```
This returns the second-highest **distinct** salary. It returns `NULL` when fewer than two distinct non-NULL salaries exist.

Alternative using a window function:
```sql
SELECT salary
FROM (
    SELECT salary,
           DENSE_RANK() OVER (ORDER BY salary DESC) AS salary_rank
    FROM Employee
) AS ranked
WHERE salary_rank = 2;
```

### 5. List departments with no employees
```sql
SELECT d.dept_id, d.dept_name
FROM Department AS d
LEFT JOIN Employee AS e
    ON e.dept_id = d.dept_id
WHERE e.emp_id IS NULL;
```
**Explanation:** A LEFT JOIN retains every department. For a department with no matching employee, `e.emp_id` is NULL, so the `WHERE` clause identifies it.

---

## Q3. Explain SQL joins and correlated/non-correlated subqueries with examples. **[6 marks]**

**Answer:** A **join** combines related rows from two table references. A **subquery** is a query nested inside another SQL statement.

Assume `Employee(emp_id, name, manager_id, dept_id)` and `Department(dept_id, dept_name)`.

### Types of joins

**1. INNER JOIN — matching rows only**
```sql
SELECT e.name, d.dept_name
FROM Employee e
INNER JOIN Department d ON d.dept_id = e.dept_id;
```
**2. LEFT JOIN — all left rows and matching right rows**
```sql
SELECT e.name, d.dept_name
FROM Employee e
LEFT JOIN Department d ON d.dept_id = e.dept_id;
```
**3. RIGHT JOIN — all right rows and matching left rows**
```sql
SELECT e.name, d.dept_name
FROM Employee e
RIGHT JOIN Department d ON d.dept_id = e.dept_id;
```
**4. FULL OUTER JOIN — all rows from both sides**
```sql
SELECT e.name, d.dept_name
FROM Employee e
FULL OUTER JOIN Department d ON d.dept_id = e.dept_id;
```
Unmatched columns from the other side are NULL.

**5. CROSS JOIN — Cartesian product**
```sql
SELECT e.name, d.dept_name
FROM Employee e
CROSS JOIN Department d;
```
Every employee is paired with every department.

**6. SELF JOIN — table joined to itself**
```sql
SELECT e.name AS employee,
       m.name AS manager
FROM Employee e
LEFT JOIN Employee m ON m.emp_id = e.manager_id;
```
Useful for hierarchical relationships such as employee-manager.

### Subqueries

**Non-correlated subquery:** Runs independently of the outer row.
```sql
SELECT name, salary
FROM Employee
WHERE salary > (SELECT AVG(salary) FROM Employee);
```
The inner query calculates one overall average.

**Correlated subquery:** Refers to an outer-query column.
```sql
SELECT e.name, e.salary, e.dept_id
FROM Employee e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM Employee e2
    WHERE e2.dept_id = e.dept_id
);
```
The inner average is related to the current employee's department.

### Join summary chart

| Join | Result |
|---|---|
| INNER | Intersection of matching rows |
| LEFT | All left rows + matches |
| RIGHT | All right rows + matches |
| FULL | All rows from both sides |
| CROSS | Every possible pair |
| SELF | A table related to itself |

**Exam tip:** Draw two overlapping circles for INNER JOIN, highlight the left circle for LEFT JOIN, the right circle for RIGHT JOIN, and both circles for FULL JOIN. This is a simplified visual of row matching, not a replacement for SQL NULL semantics.

---

## Q4. Explain 1NF, 2NF, 3NF and BCNF with a suitable example and decomposition. **[6 marks]**

**Answer:** Normalization structures relations to reduce redundancy and anomalies.

Consider an initial relation:

`Enrollment(student_id, student_name, course_id, course_name, instructor_id, instructor_name, grade)`

Assume the functional dependencies:
```text
student_id → student_name
course_id → course_name, instructor_id
instructor_id → instructor_name
(student_id, course_id) → grade
```
The candidate key is `(student_id, course_id)`.

### 1NF — First Normal Form
A relation is in 1NF when each attribute contains a single atomic value and there are no repeating groups or multivalued cells.

**Example:** Store one course per enrollment row; do not store `course_id = "C1,C2,C3"` in a single cell.

### 2NF — Second Normal Form
A relation must be in 1NF and every non-prime attribute must depend on the whole candidate key, not a proper subset.

Here `student_id → student_name` and `course_id → course_name, instructor_id` are partial dependencies on parts of the composite key. Decompose into:
```text
Student(student_id, student_name)
Course_1(course_id, course_name, instructor_id, instructor_name)
Enrollment(student_id, course_id, grade)
```
Now the student and course descriptive attributes are not repeated in each enrollment record.

### 3NF — Third Normal Form
A relation must be in 2NF and have no prohibited transitive dependency of a non-prime attribute on a key.

In `Course_1`, `course_id → instructor_id` and `instructor_id → instructor_name`; thus `course_id → instructor_name` transitively. Decompose further:
```text
Course(course_id, course_name, instructor_id)
Instructor(instructor_id, instructor_name)
```

### BCNF — Boyce–Codd Normal Form
For every non-trivial FD `X → Y`, `X` must be a super key. The relations in this example satisfy BCNF under the given dependencies because each determinant is a key in its relation:
- Student: `student_id` is the key.
- Course: `course_id` is the key.
- Instructor: `instructor_id` is the key.
- Enrollment: `(student_id, course_id)` is the key.

**Decomposition summary:**

<p align="center">
  <img src="images/diagram_03_secC_q4.png" alt="SECC Q4 Diagram - Explain 1NF, 2NF, 3NF and BCNF with a suitable example and decomposition." width="504" />
</p>

**Benefits:** Less duplication, fewer anomalies, and clearer integrity rules. Decomposition should also be checked for lossless join and dependency preservation.

---

## Q5. Explain FDs and attribute closure. Find the candidate key of R(A, B, C, D). Explain anomalies. **[6 marks]**

Given:
```text
R(A, B, C, D)
F = { A → B, B → C, C → D }
```

### Functional dependency
An FD `X → Y` means that equal values of `X` in any two valid rows require equal values of `Y`.

### Attribute closure
The **closure** `X+` is the set of all attributes functionally determined by `X` under the given FDs.

Calculate `A+`:
1. Start: `A+ = {A}`.
2. From `A → B`, add B: `{A, B}`.
3. From `B → C`, add C: `{A, B, C}`.
4. From `C → D`, add D: `{A, B, C, D}`.

Therefore:
```text
A+ = {A, B, C, D}
```
Since A determines every attribute, A is a super key. It is minimal because it contains only one attribute. **Candidate key = A.**

### Highest normal form
- The candidate key is a single attribute, so there can be no partial dependency on a proper subset of a composite key. The relation is in 2NF (assuming 1NF).
- `B → C` and `C → D` have determinants that are not super keys, and C and D are non-prime attributes.
- Therefore, it violates 3NF and is **in 2NF but not 3NF**.

### Anomalies
Suppose employee and department facts are stored redundantly in one table:

| emp_id | emp_name | dept_id | dept_name |
|---:|---|---:|---|
| 1 | Asha | 10 | Sales |
| 2 | Ravi | 10 | Sales |
| 3 | Meera | 20 | IT |

1. **Update anomaly:** Renaming Sales requires updating several rows. Missing one row makes data inconsistent.
2. **Insertion anomaly:** A department cannot be stored until an employee is assigned if the table requires an employee row.
3. **Deletion anomaly:** Deleting the last employee in a department may accidentally remove the only stored department details.

**Solution:** Separate Employee and Department relations and connect them through a foreign key.

---

## Q6. Explain ACID properties with a bank money-transfer example. **[6 marks]**

**Answer:** ACID properties make transactions reliable, especially when several database operations must succeed together.

Assume ₹1,000 is transferred from account A to account B.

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
In a real application, validate that the account exists and that A has sufficient funds, check affected row counts, and use suitable constraints/locking or atomic update logic.

### Four ACID properties

1. **Atomicity:** Both debit and credit succeed, or neither is committed. If the credit fails, the transaction is rolled back.
2. **Consistency:** Database rules remain valid. For example, balances must follow applicable constraints and total money is conserved by the transfer logic.
3. **Isolation:** Concurrent transfers must not interfere in a way that produces invalid results. Isolation controls what concurrent transactions can observe.
4. **Durability:** After COMMIT reports success, the committed transfer survives a crash according to the database's durability configuration.

**Transaction flow:**

<p align="center">
  <img src="images/diagram_04_secC_q6.png" alt="SECC Q6 Diagram - Explain ACID properties with a bank money-transfer example." width="284" />
</p>

**Conclusion:** Atomicity protects the transfer as one unit, consistency preserves rules, isolation protects concurrent work, and durability preserves committed results.

---

## Q7. Explain transaction states with a state diagram. Describe lost update, dirty read, non-repeatable read and phantom read. **[6 marks]**

**Answer:** A transaction passes through states from execution to successful completion or rollback.

### Transaction state diagram

<p align="center">
  <img src="images/diagram_05_secC_q7.png" alt="SECC Q7 Diagram - Explain transaction states with a state diagram. Describe lost update, dirty read, non-repeatable read and phantom read." width="376" />
</p>

**State explanation:**
- Active: statements are executing.
- Partially committed: final statement has executed; commit completion is pending.
- Committed: transaction completed successfully.
- Failed: transaction cannot continue.
- Aborted: changes have been undone.
- Terminated: transaction has left the system.

### Concurrency problems

**1. Lost update:** Two transactions read the same old value and then update it. The later write overwrites the earlier write.

Example: Balance is 1,000. T1 adds 100, T2 subtracts 50, but both read 1,000. If T1 writes 1,100 and T2 later writes 950, T1's update is lost.

**2. Dirty read:** T2 reads data written by T1 before T1 commits. If T1 rolls back, T2 has read a value that never became committed.

**3. Non-repeatable read:** T1 reads the same row twice and gets different values because T2 updates and commits that row between the reads.

**4. Phantom read:** T1 runs a predicate query twice and sees a different set of rows because T2 inserted or deleted rows that satisfy the predicate and committed.

| Problem | What changes between reads? |
|---|---|
| Lost update | One transaction's write is overwritten |
| Dirty read | Uncommitted value is read |
| Non-repeatable read | Existing row's values change |
| Phantom read | Set of rows matching a condition changes |

**Control:** Isolation levels, locks, MVCC and serializable execution techniques help prevent or control these problems.

---

## Q8. Explain partitioning types and PostgreSQL declarative partitioning. **[6 marks]**

**Answer:** **Partitioning** divides a large logical table into smaller physical pieces called partitions. The application can query the parent table while PostgreSQL accesses relevant partitions where partition pruning is possible.

### Main partitioning approaches

1. **Horizontal partitioning:** Divides rows among partitions. Example: sales records separated by year.
2. **Vertical partitioning:** Divides columns into related tables, commonly keeping frequently used columns together and less-used or large columns separately. It usually requires a key to join the vertical fragments back together.

### Declarative partition types

- **Range:** Partition by ranges, e.g. dates from January to April.
- **List:** Partition by discrete values, e.g. region or status.
- **Hash:** PostgreSQL hashes the partition key and distributes rows among a specified number of partitions.

### PostgreSQL range partitioning example
```sql
CREATE TABLE Sales (
    sale_id     BIGINT,
    sale_date   DATE NOT NULL,
    customer_id BIGINT,
    amount      NUMERIC(12, 2),
    PRIMARY KEY (sale_id, sale_date)
) PARTITION BY RANGE (sale_date);

CREATE TABLE Sales_2026_Q1
PARTITION OF Sales
FOR VALUES FROM ('2026-01-01') TO ('2026-04-01');

CREATE TABLE Sales_2026_Q2
PARTITION OF Sales
FOR VALUES FROM ('2026-04-01') TO ('2026-07-01');
```
PostgreSQL range upper bounds are exclusive. The partitioned primary key includes the partition key (`sale_date`), because a unique or primary-key constraint on a partitioned table generally must include all partition-key columns.

### List partitioning example
```sql
CREATE TABLE Customer (
    customer_id BIGINT,
    region TEXT NOT NULL,
    customer_name TEXT
) PARTITION BY LIST (region);

CREATE TABLE Customer_West
PARTITION OF Customer FOR VALUES IN ('West');

CREATE TABLE Customer_East
PARTITION OF Customer FOR VALUES IN ('East');
```

### Hash partitioning example
```sql
CREATE TABLE Orders (
    order_id BIGINT,
    customer_id BIGINT NOT NULL,
    order_total NUMERIC(12, 2)
) PARTITION BY HASH (customer_id);

CREATE TABLE Orders_P0 PARTITION OF Orders
FOR VALUES WITH (MODULUS 2, REMAINDER 0);

CREATE TABLE Orders_P1 PARTITION OF Orders
FOR VALUES WITH (MODULUS 2, REMAINDER 1);
```

### Partition map

<p align="center">
  <img src="images/diagram_06_secC_q8.png" alt="SECC Q8 Diagram - Explain partitioning types and PostgreSQL declarative partitioning." width="720" />
</p>

**Advantages:** Easier management of large tables, partition pruning for relevant queries, and simpler archival or removal of old data. **Limitations:** Partition design adds administration complexity; queries that do not use the partition key may need to scan many partitions.

---

## Q9. Explain PostgreSQL JSONB, arrays, CTEs, window functions and extensions with SQL examples. **[6 marks]**

**Answer:** PostgreSQL includes advanced data types and SQL capabilities that support flexible data models and analytical queries.

### 1. JSONB
`JSONB` stores JSON in a decomposed binary form and supports efficient querying and indexing.
```sql
CREATE TABLE Product (
    product_id BIGINT PRIMARY KEY,
    details JSONB
);

INSERT INTO Product VALUES
(1, '{"brand":"Nova", "color":"blue"}'::jsonb);

SELECT product_id, details->>'brand' AS brand
FROM Product
WHERE details->>'color' = 'blue';
```
`->` returns JSON; `->>` returns text.

### 2. Arrays
PostgreSQL supports array columns and array operations.
```sql
CREATE TABLE CourseGroup (
    group_id INT PRIMARY KEY,
    skills TEXT[]
);

INSERT INTO CourseGroup VALUES (1, ARRAY['SQL', 'Python', 'React']);

SELECT * FROM CourseGroup
WHERE 'SQL' = ANY(skills);
```

### 3. Common Table Expression (CTE)
A CTE, introduced by `WITH`, names a temporary result for one statement and can improve query readability.
```sql
WITH DeptAverage AS (
    SELECT department_id, AVG(salary) AS avg_salary
    FROM Employees
    GROUP BY department_id
)
SELECT *
FROM DeptAverage
WHERE avg_salary > 50000;
```

### 4. Window functions
Window functions calculate values across a related set of rows without collapsing each group into one result row.
```sql
SELECT employee_name, department_id, salary,
       RANK() OVER (
           PARTITION BY department_id
           ORDER BY salary DESC
       ) AS salary_rank
FROM Employees;
```
This ranks employees within each department.

### 5. Extensions
Extensions add functionality to PostgreSQL. For example, `pg_trgm` supports trigram-based similarity search.
```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;

CREATE INDEX idx_product_name_trgm
ON ProductNameTable
USING GIN (product_name gin_trgm_ops);
```
`ProductNameTable` is an illustrative table and must have a `product_name` column. Extension availability and installation permissions depend on the PostgreSQL environment.

**Feature summary:**

| Feature | Main purpose |
|---|---|
| JSONB | Store and query semi-structured JSON data |
| Arrays | Store multiple values of one element type |
| CTE | Organize complex SQL into named query steps |
| Window function | Perform ranking/running/analytic calculations across rows |
| Extension | Add optional database functionality |

---

## Q10. Explain microservices architecture and components. Compare with monolithic architecture. **[6 marks]**

**Answer:** Microservices architecture divides an application into small services aligned with business capabilities. Services communicate using synchronous APIs or asynchronous messages and can be deployed independently.

### Main components

1. **Services:** Independent units such as User, Product, Order and Payment services. Each owns a focused capability and commonly manages its own data.
2. **API Gateway:** Single client-facing entry point that routes requests and may provide authentication, rate limiting and aggregation.
3. **Service Registry/Discovery:** Keeps track of service instances and their network locations so services can find each other.
4. **Message Broker:** Supports asynchronous communication through messages/events, e.g. an Order service publishes `OrderPlaced` and an Inventory service consumes it.
5. **Observability and deployment infrastructure:** Centralized logs, metrics, tracing, configuration and automated deployment support operations.

### Architecture diagram

<p align="center">
  <img src="images/diagram_07_secC_q10.png" alt="SECC Q10 Diagram - Explain microservices architecture and components. Compare with monolithic architecture." width="720" />
</p>

### Monolithic vs Microservices

| Basis | Monolithic | Microservices |
|---|---|---|
| Structure | One application unit | Multiple independent services |
| Deployment | Usually deploys as one unit | Services can deploy independently |
| Scaling | Often scales the whole app | Can scale individual services |
| Data | Commonly one shared database | Services commonly own separate data stores |
| Communication | In-process calls | Network APIs and messages |
| Complexity | Simpler initially | More operational/distributed-system complexity |
| Failure impact | A problem can affect the whole app | Isolation can limit some failures, but network failures are introduced |

**Advantages:** Independent deployment, service-level scaling and technology flexibility. **Challenges:** Network latency, distributed transactions, monitoring, service discovery and data consistency.

---

## Q11. Explain super, candidate, primary, alternate, composite and foreign keys using Student–Course. **[6 marks]**

**Answer:** Keys identify rows and create relationships among relational tables.

Consider:
```text
Student(student_id, email, name)
Course(course_id, course_name)
Enrollment(student_id, course_id, semester, grade)
```

### Types of keys

1. **Super key:** Any attribute set that uniquely identifies a row. `{student_id}` and `{student_id, name}` may both be super keys.
2. **Candidate key:** A minimal super key. If both `student_id` and `email` are unique, each can be a candidate key.
3. **Primary key:** The candidate key chosen as the main identifier, e.g. `Student.student_id`.
4. **Alternate key:** A candidate key not selected as the primary key, e.g. `Student.email`.
5. **Composite key:** A key made from two or more columns. In Enrollment, `(student_id, course_id, semester)` may identify one enrollment record.
6. **Foreign key:** Column(s) referencing a primary/unique key in another table, e.g. `Enrollment.student_id` references `Student.student_id`.

### Example SQL
```sql
CREATE TABLE Student (
    student_id INT PRIMARY KEY,
    email TEXT UNIQUE NOT NULL,
    name TEXT NOT NULL
);

CREATE TABLE Course (
    course_id INT PRIMARY KEY,
    course_name TEXT NOT NULL
);

CREATE TABLE Enrollment (
    student_id INT REFERENCES Student(student_id),
    course_id INT REFERENCES Course(course_id),
    semester TEXT NOT NULL,
    grade TEXT,
    PRIMARY KEY (student_id, course_id, semester)
);
```

### Relationship diagram

<p align="center">
  <img src="images/diagram_08_secC_q11.png" alt="SECC Q11 Diagram - Explain super, candidate, primary, alternate, composite and foreign keys using Student–Course." width="456" />
</p>

Student and Course have an M:N relationship, resolved by the Enrollment associative table. The selected composite key prevents duplicate enrollment for the same student, course and semester.

---

## Q12. Draw an ER diagram for a Library Management System including a weak entity and an M:N relationship. Convert it into relational tables. **[6 marks]**

**Answer:** A Library Management System stores books, physical copies, members and loans. A BookCopy can be modelled as a **weak entity** because its copy number is unique only within its owning Book. Member and BookCopy have a many-to-many lending relationship over time, resolved through Loan.

### ER diagram

<p align="center">
  <img src="images/diagram_09_secC_q12.png" alt="SECC Q12 Diagram - Draw an ER diagram for a Library Management System including a weak entity and an M:N relationship. Convert it into relational tables." width="346" />
</p>

**Weak entity:** `BOOK_COPY` is identified by the owner's key `isbn` plus its partial key `copy_no`. Its full key is `(isbn, copy_no)`.

**M:N relationship:** A Member can borrow many BookCopy items over time; a BookCopy can be loaned to many Members over time. `LOAN` represents each lending event and resolves the M:N association.

### Relational table conversion
```sql
CREATE TABLE Book (
    isbn VARCHAR(20) PRIMARY KEY,
    title TEXT NOT NULL,
    author TEXT
);

CREATE TABLE BookCopy (
    isbn VARCHAR(20) NOT NULL REFERENCES Book(isbn),
    copy_no INT NOT NULL,
    copy_status TEXT NOT NULL,
    PRIMARY KEY (isbn, copy_no)
);

CREATE TABLE Member (
    member_id INT PRIMARY KEY,
    member_name TEXT NOT NULL,
    phone TEXT
);

CREATE TABLE Loan (
    loan_id BIGINT PRIMARY KEY,
    member_id INT NOT NULL REFERENCES Member(member_id),
    isbn VARCHAR(20) NOT NULL,
    copy_no INT NOT NULL,
    issue_date DATE NOT NULL,
    due_date DATE NOT NULL,
    return_date DATE,
    FOREIGN KEY (isbn, copy_no)
        REFERENCES BookCopy(isbn, copy_no)
);
```

**Conversion rules:** Strong entities become tables; attributes become columns; key attributes become primary keys; weak entity tables include the owner's primary key; M:N relationships become a separate relation with foreign keys to both participating entities.

---

## Q13. For R(A, B, C, D, E), find the candidate key, highest normal form and decompose up to 3NF. **[6 marks]**

Given:
```text
R(A, B, C, D, E)
F = { A → B, B → C, CD → E }
```

### 1. Find the candidate key using closure
Attributes A and D do not appear on the right side of any given FD. Therefore, both must be included in every candidate key.

Calculate `(AD)+`:
1. Start with `{A, D}`.
2. From `A → B`, add B: `{A, B, D}`.
3. From `B → C`, add C: `{A, B, C, D}`.
4. From `CD → E`, add E: `{A, B, C, D, E}`.

Thus `(AD)+` contains all attributes. Neither A nor D can be removed, so **candidate key = AD**.

### 2. Highest normal form
- Prime attributes: A and D. Non-prime attributes: B, C and E.
- `A → B` is a partial dependency because A is a proper subset of candidate key AD and B is non-prime.
- Therefore, the relation violates 2NF.
- Assuming atomic values (1NF), the **highest normal form is 1NF**.

### 3. Decomposition up to 3NF
Use the dependencies to form:
```text
R1(A, B)       from A → B
R2(B, C)       from B → C
R3(C, D, E)    from CD → E
R4(A, D)       candidate-key relation to ensure a key is represented
```

**Key checks:**
- In R1, A is a key.
- In R2, B is a key.
- In R3, CD is a key.
- In R4, AD is a key.

These relations are in BCNF under the projected dependencies shown, and therefore also satisfy 3NF. The key relation R4 ensures the decomposition contains a candidate key of the original relation; the FD relations preserve the stated dependencies.

**Decomposition diagram:**

<p align="center">
  <img src="images/diagram_10_secC_q13.png" alt="SECC Q13 Diagram - For R(A, B, C, D, E), find the candidate key, highest normal form and decompose up to 3NF." width="720" />
</p>

**Conclusion:** Candidate key is AD; highest normal form of the original relation is 1NF; the listed decomposition removes the partial/transitive dependencies while preserving the stated FDs and supporting lossless reconstruction through the key relation.

---

## Q14. Explain lossless-join and dependency-preserving decomposition with examples. **[6 marks]**

**Answer:** Decomposition splits one relation into smaller relations to reduce redundancy. A good decomposition should ideally be **lossless** and **dependency preserving**.

### 1. Lossless-join decomposition
A decomposition is lossless if joining the smaller relations reconstructs exactly the original relation, without spurious tuples.

Example:
```text
R(EmployeeID, DeptID, DeptName)
FD: DeptID → DeptName
```
Decompose into:
```text
R1(EmployeeID, DeptID)
R2(DeptID, DeptName)
```
The common attribute is `DeptID`. Since `DeptID → DeptName`, the common attribute determines all attributes of R2. Therefore, this binary decomposition is lossless under the given FD.

<p align="center">
  <img src="images/diagram_11_secC_q14.png" alt="SECC Q14 Diagram - Explain lossless-join and dependency-preserving decomposition with examples." width="720" />
</p>

### 2. Dependency preservation
A decomposition is dependency preserving if original functional dependencies can be checked on the decomposed relations without joining them.

Example:
```text
R(A, B, C)
FDs: A → B, B → C
```
Decompose into:
```text
R1(A, B)
R2(B, C)
```
- `A → B` can be checked inside R1.
- `B → C` can be checked inside R2.
Therefore, both dependencies are preserved.

### Comparison
| Lossless join | Dependency preservation |
|---|---|
| Ensures no information is lost or invented during reconstruction | Ensures dependencies can be checked without joining tables |
| Focuses on correct reconstruction | Focuses on efficient integrity enforcement |
| Tested using common attributes and FDs for binary decompositions | Tested by checking whether projected dependencies imply the original FDs |

**Important:** A decomposition can be lossless but not dependency preserving. Both properties should be evaluated separately.

---

## Q15. Explain query processing steps with a neat diagram. **[6 marks]**

**Answer:** **Query processing** converts a user SQL statement into an efficient execution plan and returns its result.

### Steps

1. **Parsing and validation:** The parser checks SQL grammar. Semantic checks verify table/column names, data types and permissions. A parse tree is produced.
2. **Translation:** The query is converted into an internal logical representation, such as relational algebra or a logical query plan.
3. **Query optimization:** The optimizer evaluates alternative plans. It estimates costs using table statistics and chooses access paths, join order and join methods.
4. **Plan generation:** A physical execution plan is prepared, such as sequential scan, index scan, nested-loop join, hash join or merge join.
5. **Execution:** The execution engine runs the chosen operators and accesses storage/buffers.
6. **Result delivery:** The DBMS returns rows or a command status to the client.

### Query processing diagram

<p align="center">
  <img src="images/diagram_12_secC_q15.png" alt="SECC Q15 Diagram - Explain query processing steps with a neat diagram." width="220" />
</p>

### Example
```sql
SELECT employee_name
FROM Employees
WHERE department_id = 20;
```
The optimizer may choose a sequential scan or an index scan on `department_id`, depending on table size, selectivity, statistics and available indexes.

**Why optimization matters:** Equivalent SQL plans can require very different amounts of CPU, memory and disk I/O. A good plan reduces execution cost.

---

## Q16. Write SQL queries for Student and Course. **[6 marks]**

Given:
```text
Student(student_id, name, marks, course_id)
Course(course_id, course_name)
```

### 1. Display each student with the course name
```sql
SELECT s.student_id, s.name, c.course_name
FROM Student s
INNER JOIN Course c
    ON c.course_id = s.course_id;
```

### 2. Find students scoring above the overall average marks
```sql
SELECT student_id, name, marks
FROM Student
WHERE marks > (SELECT AVG(marks) FROM Student);
```
The inner query is non-correlated and calculates the overall average once logically.

### 3. Find the topper of each course using a correlated subquery
```sql
SELECT s.student_id, s.name, s.course_id, s.marks
FROM Student s
WHERE s.marks = (
    SELECT MAX(s2.marks)
    FROM Student s2
    WHERE s2.course_id = s.course_id
);
```
This returns all students tied for the highest marks in their course. The inner query refers to `s.course_id` from the outer query.

### 4. Count students in each course
```sql
SELECT c.course_id, c.course_name,
       COUNT(s.student_id) AS student_count
FROM Course c
LEFT JOIN Student s
    ON s.course_id = c.course_id
GROUP BY c.course_id, c.course_name;
```
`COUNT(s.student_id)` returns zero for courses without students; `COUNT(*)` would count the preserved left-side row.

### 5. List courses with no students
```sql
SELECT c.course_id, c.course_name
FROM Course c
LEFT JOIN Student s
    ON s.course_id = c.course_id
WHERE s.student_id IS NULL;
```
**Explanation:** The LEFT JOIN retains all courses. No matching student produces NULL in the student columns.

---

## Q17. Explain indexing in DBMS. Compare B-tree and hash indexes, and state when an index should not be used. **[6 marks]**

**Answer:** An **index** is a data structure that helps the DBMS locate rows without scanning the entire table. It improves suitable read queries but uses storage and adds work to data modifications.

### How an index works
A B-tree index stores ordered key values with references to table rows. When a query filters on an indexed column, the database can navigate the index to find qualifying rows.

<p align="center">
  <img src="images/diagram_13_secC_q17.png" alt="SECC Q17 Diagram - Explain indexing in DBMS. Compare B-tree and hash indexes, and state when an index should not be used." width="720" />
</p>

### B-tree vs Hash index

| B-tree | Hash |
|---|---|
| Stores keys in sorted order | Uses a hash function to locate bucket entries |
| Supports equality and range conditions | Supports equality comparisons |
| Can support ordered scans and many comparison operators | Does not support range ordering |
| General-purpose default for many PostgreSQL indexes | Specialized for equality lookup |

```sql
CREATE INDEX idx_emp_salary ON Employees(salary); -- B-tree default
CREATE INDEX idx_emp_dept_hash ON Employees USING HASH(department_id);
```

### When an index may not be useful
1. Very small tables where a sequential scan is cheaper.
2. Columns with very low selectivity (e.g. a boolean column) unless the query pattern and index type make it useful.
3. Columns rarely used in filtering, joining or ordering.
4. Tables with extremely frequent writes where index-maintenance cost outweighs read benefits.
5. Queries that retrieve a large proportion of the table.

**Other PostgreSQL index types:** GIN (arrays/JSONB/full text), GiST (specialized operators), SP-GiST and BRIN.

**Conclusion:** Indexes are not automatically beneficial. Use query plans and workload measurements to decide which indexes to keep.

---

## Q18. Explain lock-based concurrency control, 2PL and Strict 2PL. How are deadlocks detected and prevented? **[6 marks]**

**Answer:** **Concurrency control** coordinates simultaneous transactions so that database consistency is preserved.

### Lock-based concurrency control
A transaction requests a lock before accessing data.
- **Shared lock (S):** Permits compatible reads.
- **Exclusive lock (X):** Required for modification and conflicts with other S and X locks on the same item under the basic model.

**Lock compatibility:**

| Requested / Existing | S | X |
|---|---:|---:|
| S | Compatible | Not compatible |
| X | Not compatible | Not compatible |

### Two-Phase Locking (2PL)
2PL has two phases:
1. **Growing phase:** Transaction may acquire locks but cannot release locks.
2. **Shrinking phase:** Transaction may release locks but cannot acquire new locks.

2PL ensures conflict serializability, though basic 2PL can still allow cascading rollbacks.

### Strict 2PL
Under **Strict 2PL**, a transaction holds its exclusive locks until it commits or aborts. This prevents other transactions from reading or overwriting uncommitted writes and avoids cascading aborts caused by those writes. Some descriptions use rigorous 2PL for holding both shared and exclusive locks until completion; distinguish the terms according to the course convention.

### Locking timeline
```text
Transaction T1:
LOCK-X(A) → READ(A) → WRITE(A) → LOCK-X(B) → WRITE(B)
        Growing phase                 |
                                      COMMIT → unlock A and B
                         Shrinking phase begins on unlock
```

### Deadlock
A deadlock occurs when transactions wait in a cycle.

<p align="center">
  <img src="images/diagram_14_secC_q18.png" alt="SECC Q18 Diagram - Explain lock-based concurrency control, 2PL and Strict 2PL. How are deadlocks detected and prevented?" width="720" />
</p>

**Detection:** Build a wait-for graph. A cycle indicates a deadlock. The DBMS selects a victim transaction and rolls it back to break the cycle. PostgreSQL performs deadlock detection and aborts one participant.

**Prevention/avoidance methods:**
- Acquire locks in a consistent global order.
- Keep transactions short and avoid user interaction while holding locks.
- Use timestamp-based methods such as wait-die or wound-wait in systems that implement them.
- Use timeouts as a practical safeguard.

---

## Q19. Explain database clustering. Compare active-active and active-passive clusters, and describe failover. **[6 marks]**

**Answer:** Database clustering combines multiple nodes to improve availability, performance or fault tolerance. Nodes may share a workload, maintain replicated data or provide a standby service.

### Active-active cluster
- Multiple nodes actively serve requests at the same time.
- Load may be distributed across nodes.
- Requires coordination/replication and careful handling of writes and consistency.
- A node failure may leave the remaining nodes serving traffic, subject to capacity and architecture.

### Active-passive cluster
- One node is active and handles the primary workload.
- One or more passive standby nodes receive replicated data and wait.
- If the active node fails, a standby is promoted.
- Often simpler to reason about than multi-writer active-active, but standby resources may be underused.

| Basis | Active-active | Active-passive |
|---|---|---|
| Workload | Multiple nodes serve traffic | Primary serves; standby waits or serves limited reads |
| Resource use | More fully utilized | Standby may be mostly idle |
| Complexity | Higher coordination and consistency complexity | Often simpler failover model |
| Failure | Remaining active nodes continue if capacity permits | Standby is promoted |

### Failover process
1. Health monitoring detects that the active node is unavailable.
2. The cluster manager determines that failover is required.
3. A suitable standby is promoted or service is moved.
4. Clients reconnect to the new active endpoint.
5. The failed node is repaired and may later rejoin as a standby.

<p align="center">
  <img src="images/diagram_15_secC_q19.png" alt="SECC Q19 Diagram - Explain database clustering. Compare active-active and active-passive clusters, and describe failover." width="424" />
</p>

**Real-world example:** A banking application can keep a standby database synchronized with its primary. If the primary server fails, orchestration promotes the standby and directs application connections to it. Replication lag and split-brain protection must be considered.

---

## Q20. Explain sharding strategies (range, hash and directory-based) with advantages and challenges. **[6 marks]**

**Answer:** **Sharding** distributes rows of a logical dataset across multiple database servers (shards). It can increase total storage and throughput by distributing workload.

### 1. Range-based sharding
Rows are assigned according to ranges of a shard key.

Example:
- Shard 1: `customer_id` 1–100,000
- Shard 2: `customer_id` 100,001–200,000

**Advantages:** Range queries can target relevant shard(s); easy to understand. **Challenges:** Uneven growth or recent-key concentration can create hotspots.

### 2. Hash-based sharding
A hash function maps the shard key to a shard.

Example:
```text
shard_number = hash(customer_id) mod number_of_shards
```
**Advantages:** Often distributes rows more evenly. **Challenges:** Range queries may touch many shards; changing shard count can require expensive redistribution unless a suitable consistent-hashing scheme is used.

### 3. Directory-based sharding
A lookup directory stores the mapping between a key (or key range) and its shard.

Example:
```text
customer_id 1001 → Shard A
customer_id 1002 → Shard C
customer_id 1003 → Shard B
```
**Advantages:** Flexible placement and easier movement of selected tenants/records. **Challenges:** Directory availability, lookup overhead and keeping the mapping consistent.

### Comparison

| Strategy | Mapping | Advantage | Challenge |
|---|---|---|---|
| Range | Key ranges | Efficient range targeting | Hotspots and uneven shard sizes |
| Hash | Hash(key) | More even distribution | Poor range-query locality; resharding |
| Directory | Lookup table | Flexible mapping | Directory maintenance and availability |

### Sharding diagram

<p align="center">
  <img src="images/diagram_16_secC_q20.png" alt="SECC Q20 Diagram - Explain sharding strategies (range, hash and directory-based) with advantages and challenges." width="552" />
</p>

**Important design considerations:** Choose a high-cardinality shard key, keep commonly joined data near each other when possible, plan resharding, replicate where needed, and consider cross-shard transactions and queries.

---

## Q21. Write SQL queries for Employees and explain query optimization. **[6 marks]**

Given `Employees(employee_id, employee_name, department_id, salary)`.

### 1. Retrieve employees whose salary is greater than 30,000
```sql
SELECT employee_id, employee_name, department_id, salary
FROM Employees
WHERE salary > 30000;
```

### 2. Display employees department-wise in descending order of salary
```sql
SELECT employee_id, employee_name, department_id, salary
FROM Employees
ORDER BY department_id ASC, salary DESC;
```
This groups rows visually by department and sorts salaries from highest to lowest within each department. SQL result order is guaranteed only when `ORDER BY` is specified.

### 3. How query optimization improves execution
- **Index selection:** An index on `salary` may help the first query if the predicate is selective and the table is large.
- **Composite index:** An index such as `(department_id, salary DESC)` may help some workloads for the second query, depending on the plan and table distribution.
- **Statistics:** `ANALYZE` provides planner statistics used to estimate row counts and costs.
- **Plan selection:** The optimizer may choose sequential scan, index scan, bitmap scan or another plan.
- **Avoid unnecessary work:** Select only required columns rather than `SELECT *` when appropriate.
- **Measure:** Use `EXPLAIN (ANALYZE, BUFFERS)` to inspect actual execution and I/O; remember that ANALYZE executes the statement.

Possible indexes (create only after considering the workload):
```sql
CREATE INDEX idx_employees_salary
ON Employees(salary);

CREATE INDEX idx_employees_department_salary
ON Employees(department_id, salary DESC);
```

**Conclusion:** Query optimization reduces unnecessary scanning, sorting and I/O, but an index is useful only when its benefit exceeds its storage and write-maintenance cost.

---

## Q22. Explain PostgreSQL constraints with SQL examples and their importance. **[6 marks]**

**Answer:** A **constraint** is a rule enforced by the database to preserve valid and consistent data.

### 1. PRIMARY KEY
Uniquely identifies each row and cannot be NULL.
```sql
CREATE TABLE Student (
    student_id INT PRIMARY KEY,
    name TEXT NOT NULL
);
```
### 2. FOREIGN KEY
Ensures a value references an existing key in another table (subject to NULL rules).
```sql
CREATE TABLE Enrollment (
    enrollment_id INT PRIMARY KEY,
    student_id INT REFERENCES Student(student_id)
);
```
### 3. UNIQUE
Prevents duplicate values in the constrained column or column combination.
```sql
CREATE TABLE UserAccount (
    user_id INT PRIMARY KEY,
    email TEXT UNIQUE
);
```
In PostgreSQL, a UNIQUE constraint permits multiple NULL values by default because NULL values are not considered equal for ordinary uniqueness checking. `NULLS NOT DISTINCT` is available in supported versions when NULLs should be treated as equal.

### 4. NOT NULL
Requires a column to have a value.
```sql
CREATE TABLE Course (
    course_id INT PRIMARY KEY,
    course_name TEXT NOT NULL
);
```
### 5. CHECK
Requires a Boolean condition to be true or unknown for each row; a NULL value may therefore pass a CHECK unless `NOT NULL` is also specified.
```sql
CREATE TABLE Product (
    product_id INT PRIMARY KEY,
    price NUMERIC(10,2) NOT NULL CHECK (price >= 0),
    stock INT CHECK (stock >= 0)
);
```

### Summary table

| Constraint | Purpose |
|---|---|
| PRIMARY KEY | Unique row identity; not NULL |
| FOREIGN KEY | Referential integrity between tables |
| UNIQUE | Prevent duplicate key values |
| NOT NULL | Require a value |
| CHECK | Enforce a row-level Boolean condition |

**Importance:** Constraints reject invalid data regardless of which application sends the SQL, protect relationships, reduce application-side errors and maintain database integrity.

---

## Q23. Explain SQL isolation levels and state which concurrency problems each level prevents. **[6 marks]**

**Answer:** An **isolation level** determines how much one concurrent transaction can observe the work of another. The SQL standard defines four common isolation levels.

### Isolation levels

1. **Read Uncommitted:** The weakest standard level; the standard permits dirty reads. PostgreSQL treats Read Uncommitted as Read Committed, so dirty reads do not occur in PostgreSQL.
2. **Read Committed:** A transaction sees only committed data. A new statement can see changes committed by other transactions since the previous statement. Dirty reads are prevented; non-repeatable reads and phantoms may occur.
3. **Repeatable Read:** Repeated reads of rows remain stable within the transaction. Under the SQL standard, phantom reads may still occur. PostgreSQL's Repeatable Read uses snapshot isolation and prevents phantom reads, although serialization anomalies can still occur.
4. **Serializable:** Provides behavior equivalent to some serial ordering of transactions. The DBMS may abort a transaction when it detects a serialization conflict; the application must be prepared to retry.

### Standard anomaly prevention table

| Isolation level | Dirty read | Non-repeatable read | Phantom read |
|---|---:|---:|---:|
| Read Uncommitted (SQL standard) | Possible | Possible | Possible |
| Read Committed | Prevented | Possible | Possible |
| Repeatable Read (SQL standard) | Prevented | Prevented | Possible |
| Serializable | Prevented | Prevented | Prevented |

**PostgreSQL-specific note:** PostgreSQL maps Read Uncommitted to Read Committed. Its Repeatable Read prevents phantom reads under its snapshot implementation, but Serializable is still needed to prevent serialization anomalies not captured by the simpler three-anomaly table.

### Conceptual strength chart
```text
Lower isolation / more concurrency
Read Uncommitted
      ↓
Read Committed
      ↓
Repeatable Read
      ↓
Serializable
Higher isolation / stronger serial behavior
```

**Selection:** Use the weakest level that correctly supports the application's business rules. Stronger isolation may cause more waiting or transaction retries.

---

## Q24. Explain database clustering and its working with a real-world example. Describe replication, load balancing and failover. **[6 marks]**

**Answer:** A **database cluster** is a group of coordinated database nodes used to provide high availability, workload distribution and/or scalability.

### Main concepts

1. **Replication:** Copies data from one node to another. It may be synchronous or asynchronous. Synchronous replication can provide stronger commit guarantees but may add latency; asynchronous replication may have a replication lag and possible data loss on failover.
2. **Load balancing:** Distributes eligible incoming requests, often read queries, among nodes. Write traffic may still need to go to a primary node depending on the database architecture.
3. **Failover:** Switches service to a healthy node when the current active/primary node fails.
4. **Cluster manager/health monitoring:** Monitors node health, coordinates promotion and helps avoid conflicting primaries (split brain).

### Working diagram

<p align="center">
  <img src="images/diagram_17_secC_q24.png" alt="SECC Q24 Diagram - Explain database clustering and its working with a real-world example. Describe replication, load balancing and failover." width="399" />
</p>

### Real-world example
An online shopping company receives product searches and orders. Writes are sent to the primary database; selected read queries may go to replicas. The primary continuously replicates changes. If the primary fails, a healthy replica may be promoted and the application reconnects to it.

### Benefits and challenges
- Higher availability and recovery capability.
- Read scaling when replicas are used appropriately.
- Additional cost and operational complexity.
- Replication lag, failover time, split-brain prevention and consistency must be planned.

**Distinction:** Clustering describes the multi-node architecture; replication copies data; load balancing distributes traffic; failover restores service after failure.

---

## Q25. Write department average and above-department-average queries. Explain correlated subquery. **[6 marks]**

Given `Employees(employee_id, employee_name, department_id, salary)`.

### 1. Calculate average salary of each department
```sql
SELECT department_id,
       AVG(salary) AS average_salary
FROM Employees
GROUP BY department_id
ORDER BY department_id;
```

### 2. Retrieve employees earning more than their department's average
```sql
SELECT e.employee_id,
       e.employee_name,
       e.department_id,
       e.salary
FROM Employees AS e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM Employees AS e2
    WHERE e2.department_id = e.department_id
);
```

### 3. Explain the correlated subquery
- The outer query examines one employee row, represented by alias `e`.
- The inner query calculates the average salary for the department of that employee.
- The condition `e2.department_id = e.department_id` refers to the outer query, so the subquery is correlated.
- The employee is returned only when their salary is greater than that department average.

**Alternative using a window function:**
```sql
SELECT employee_id, employee_name, department_id, salary
FROM (
    SELECT e.*,
           AVG(salary) OVER (PARTITION BY department_id) AS dept_avg
    FROM Employees e
) AS x
WHERE salary > dept_avg;
```

**Flow:**

<p align="center">
  <img src="images/diagram_18_secC_q25.png" alt="SECC Q25 Diagram - Write department average and above-department-average queries. Explain correlated subquery." width="293" />
</p>

---

## Q26. What is concurrency control? Explain shared and exclusive locks with examples and how locking maintains consistency. **[6 marks]**

**Answer:** **Concurrency control** is the set of DBMS techniques that coordinate simultaneous transactions so that their operations do not produce invalid or inconsistent results.

### Shared lock (S)
- Used when a transaction reads a data item under a lock-based protocol.
- Multiple transactions can hold shared locks on the same item at the same time.
- A shared lock conflicts with an exclusive lock.

### Exclusive lock (X)
- Used when a transaction modifies a data item.
- Only one transaction may hold an exclusive lock on an item at a time under the basic lock model.
- It conflicts with both shared and exclusive locks.

### Lock compatibility table

| Requested lock / Existing lock | Shared (S) | Exclusive (X) |
|---|---:|---:|
| Shared (S) | Compatible | Not compatible |
| Exclusive (X) | Not compatible | Not compatible |

### Example
Suppose two transactions access a bank account balance:
- T1 reads the balance and obtains an S lock.
- T2 also wants to read the balance and may obtain another S lock.
- T3 wants to update the balance and requests an X lock. It must wait until conflicting shared locks are released.
- Once T3 obtains the X lock, other transactions cannot obtain S or X locks on that data item until T3 releases it.

<p align="center">
  <img src="images/diagram_19_secC_q26.png" alt="SECC Q26 Diagram - What is concurrency control? Explain shared and exclusive locks with examples and how locking maintains consistency." width="693" />
</p>

### How locking maintains consistency
1. Prevents conflicting reads and writes from interfering.
2. Helps avoid lost updates.
3. Under suitable protocols such as 2PL, ensures conflict-serializable schedules.
4. Strict locking of writes prevents other transactions from reading uncommitted changes.

**Limitation:** Locks can cause blocking and deadlocks. A DBMS needs deadlock detection/prevention and sensible transaction design.

---

# Final Revision Kit

## A. Important Definitions

| Term | Quick definition |
|---|---|
| Entity | Distinguishable real-world object represented in a database |
| Attribute | Property describing an entity |
| Relationship | Association between entities |
| Weak entity | Entity identified using its owner's key and a partial key |
| Cardinality | Number of entity instances associated through a relationship |
| Functional dependency | Relationship where one attribute set determines another |
| Attribute closure | All attributes functionally determined by a given attribute set |
| Normalization | Organizing relations to reduce redundancy and anomalies |
| Transaction | Logical unit of database work |
| ACID | Atomicity, Consistency, Isolation, Durability |
| Index | Auxiliary data structure that accelerates suitable data retrieval |
| Partitioning | Splitting a logical table into smaller partitions |
| Sharding | Distributing data across database nodes |
| Shard key | Attribute(s) used to choose a shard |
| MVCC | Multi-Version Concurrency Control; manages row versions for concurrent transactions |
| VACUUM | PostgreSQL maintenance that makes dead-tuple space reusable and supports visibility/transaction-ID maintenance |
| Query optimization | Choosing an efficient execution plan among equivalent plans |
| Correlated subquery | Subquery that refers to a column from its outer query |
| Lossless decomposition | Decomposition that reconstructs the original relation without spurious tuples |
| Dependency preservation | Ability to enforce original FDs on decomposed relations without joining them |
| Deadlock | Cycle of transactions waiting for one another's locks |
| Shared lock | Compatible read lock in the basic lock model |
| Exclusive lock | Conflicting lock used for modifications |
| Microservices | Independently deployable services aligned to business capabilities |
| API gateway | Entry point that routes client requests to backend services |
| Failover | Switching service to a healthy node after a failure |

## B. Important Comparisons

### 1. SQL commands

| Command | Effect | Filter rows? | Structure remains? |
|---|---|---:|---:|
| DELETE | Removes rows | Yes | Yes |
| TRUNCATE | Removes all rows efficiently | No | Yes |
| DROP | Removes database object | No | No |

### 2. Normal forms

| Normal form | Main requirement / problem removed |
|---|---|
| 1NF | Atomic values; no repeating groups |
| 2NF | 1NF plus no partial dependency of non-prime attributes on a candidate key |
| 3NF | For each non-trivial FD, determinant is a super key or RHS is prime |
| BCNF | Every determinant of a non-trivial FD is a super key |

### 3. Joins

| Join | Rows returned |
|---|---|
| INNER | Matching rows only |
| LEFT | All left rows and matching right rows |
| RIGHT | All right rows and matching left rows |
| FULL OUTER | All rows from both sides, matching where possible |
| CROSS | Cartesian product |
| SELF | A table joined to itself |

### 4. Partitioning and sharding

| Partitioning | Sharding |
|---|---|
| Divides a logical table into partitions | Distributes records across database nodes |
| Often within one database instance | Across multiple instances/servers |
| Range/list/hash strategies | Range/hash/directory routing strategies |

### 5. PostgreSQL JSON and index types

| Feature | Main use |
|---|---|
| JSON | Preserve JSON textual representation |
| JSONB | Queryable binary JSON representation; supports indexing |
| B-tree | General equality, range and ordering |
| Hash | Equality |
| GIN | Arrays, JSONB and full-text search |
| GiST | Specialized operators and extensible search |
| BRIN | Very large tables with naturally correlated physical order |
| SP-GiST | Partitioned search structures for suitable data types |

### 6. Transaction isolation

| Level | Main behavior |
|---|---|
| Read Uncommitted | Weakest standard level; PostgreSQL treats it as Read Committed |
| Read Committed | Each statement sees committed data as of its snapshot |
| Repeatable Read | Stable transaction snapshot; PostgreSQL prevents phantoms but not all serialization anomalies |
| Serializable | Strongest; transactions behave as if serial, with possible retry errors |

### 7. Concurrency locks

| Shared lock | Exclusive lock |
|---|---|
| Read access | Modification access |
| Compatible with other shared locks | Conflicts with shared and exclusive locks |
| Multiple readers | One exclusive holder |

## C. Diagram and Flowchart Index

| Question | Topic | Diagram to practise | Essential labels | Priority |
|---|---|---|---|---|
| B1 / C1 | ER model | Hospital ER diagram | Patient, Doctor, Appointment, Department, cardinalities | High |
| C4 | Normalization | Normalization decomposition flow | 1NF, 2NF, 3NF, BCNF | High |
| C6 | ACID | Bank transfer flow | Debit, credit, commit, rollback | High |
| C7 | Transaction states | State-transition diagram | Active, failed, aborted, committed | High |
| C8 | Partitioning | Parent and partitions | Range, list, hash | High |
| C10 | Microservices | Service architecture | Gateway, services, registry, broker | High |
| C11–C12 | Keys / ER | Student-Course and Library ERD | PK, FK, weak entity, M:N | High |
| C13–C14 | Decomposition | Relation split and join | FDs, candidate key, lossless, preserved | High |
| C15 | Query processing | Processing pipeline | Parser, translator, optimizer, executor | High |
| C17 | Indexing | Index/scan decision | Planner, index scan, sequential scan | Medium |
| C18 / C26 | Concurrency | Lock compatibility and wait-for graph | S lock, X lock, wait, deadlock | High |
| C19 / C24 | Clustering | Primary, replica, failover | Replication, load balancer, promotion | High |
| C20 | Sharding | Router and shards | Range, hash, directory | Medium |
| C25 | Correlated query | Department average flow | Outer employee, department average | Medium |

## D. Important SQL Syntax Sheet

```sql
-- INNER JOIN
SELECT e.name, d.dept_name
FROM Employee e
JOIN Department d ON d.dept_id = e.dept_id;

-- LEFT JOIN: find rows without a match
SELECT d.*
FROM Department d
LEFT JOIN Employee e ON e.dept_id = d.dept_id
WHERE e.emp_id IS NULL;

-- GROUP BY and HAVING
SELECT dept_id, COUNT(*)
FROM Employee
GROUP BY dept_id
HAVING COUNT(*) > 5;

-- Non-correlated subquery
SELECT * FROM Employee
WHERE salary > (SELECT AVG(salary) FROM Employee);

-- Correlated subquery
SELECT e.*
FROM Employee e
WHERE salary > (
  SELECT AVG(e2.salary)
  FROM Employee e2
  WHERE e2.dept_id = e.dept_id
);

-- Window function
SELECT name, salary,
       DENSE_RANK() OVER (ORDER BY salary DESC) AS salary_rank
FROM Employee;

-- CTE
WITH DeptTotals AS (
  SELECT dept_id, AVG(salary) AS avg_salary
  FROM Employee GROUP BY dept_id
)
SELECT * FROM DeptTotals;

-- Transaction control
BEGIN;
SAVEPOINT before_change;
-- SQL changes
ROLLBACK TO SAVEPOINT before_change;
COMMIT;

-- Query plan
EXPLAIN ANALYZE
SELECT * FROM Employee WHERE dept_id = 10;
```

## E. Common Mistakes to Avoid

1. Confusing an entity with an attribute or relationship in an ER diagram.
2. Treating every super key as a candidate key; candidate keys must be minimal.
3. Forgetting that a weak entity needs its owner's key as part of its identifier.
4. Confusing `WHERE` (row filtering) with `HAVING` (group filtering).
5. Assuming `DELETE`, `TRUNCATE` and `DROP` have the same effect.
6. Forgetting that `COUNT(column)` ignores NULL values; `COUNT(*)` counts rows.
7. Using `INNER JOIN` when unmatched left-side rows must be retained.
8. Forgetting that a `LEFT JOIN` can turn into an effective inner join if a right-side condition is placed carelessly in `WHERE`.
9. Confusing partial dependency with transitive dependency.
10. Assuming 3NF and BCNF are identical; BCNF is stricter.
11. Claiming a decomposition is lossless just because the tables can be joined; check the common attributes and FDs.
12. Assuming dependency preservation and lossless join are the same property.
13. Forgetting to include the partition key in a PostgreSQL partitioned table's unique/primary-key constraint when required.
14. Treating PostgreSQL `Read Uncommitted` as permitting dirty reads; PostgreSQL maps it to `Read Committed`.
15. Saying `VACUUM` always returns space to the operating system; ordinary VACUUM generally makes space reusable within the relation.
16. Confusing JSON text storage with JSONB's decomposed representation.
17. Creating indexes on every column without checking the workload.
18. Forgetting `EXPLAIN ANALYZE` executes the statement.
19. Assuming an `IN` or `EXISTS` form is always faster; inspect plans and data.
20. Confusing partitioning within a database with sharding across database nodes.
21. Choosing a shard key that creates hotspots or causes most queries to scatter across all shards.
22. Assuming replication automatically means every replica is immediately up to date.
23. Confusing failover with load balancing.
24. Assuming a lock by itself guarantees serializability; the locking protocol matters.
25. Forgetting that deadlocks require detection/recovery or prevention.
26. Confusing dirty reads, non-repeatable reads and phantom reads.
27. Using `NOT IN` with nullable subquery results without considering SQL NULL semantics; `NOT EXISTS` is often safer.
28. Forgetting `ORDER BY` when an ordered result is required.

## F. Last-Minute Revision Checklist

- [ ] Define entity, attribute, relationship and ER notations.
- [ ] Draw the Hospital and Library ER diagrams.
- [ ] Explain strong and weak entities, cardinality and participation.
- [ ] Differentiate DELETE, TRUNCATE and DROP.
- [ ] Differentiate WHERE and HAVING; INNER and OUTER joins.
- [ ] Define functional dependency and calculate attribute closure.
- [ ] Find candidate keys and distinguish super, candidate, primary, alternate, composite and foreign keys.
- [ ] Explain 1NF, 2NF, 3NF and BCNF with decomposition.
- [ ] Explain partial and transitive dependencies, anomalies, lossless join and dependency preservation.
- [ ] Explain ACID and transaction states; draw the state diagram.
- [ ] Describe lost update, dirty read, non-repeatable read and phantom read.
- [ ] Explain isolation levels and PostgreSQL's behavior.
- [ ] Compare shared and exclusive locks; explain 2PL, Strict 2PL and deadlocks.
- [ ] Explain indexes, B-tree, hash and other PostgreSQL index types.
- [ ] Explain query processing, query optimization and `EXPLAIN ANALYZE`.
- [ ] Practise all SQL join, grouping, subquery, window function and CRUD-style queries in the question bank.
- [ ] Explain PostgreSQL VACUUM, JSON/JSONB, arrays, CTEs and extensions.
- [ ] Compare partitioning and sharding; explain range, list, hash and directory-based strategies.
- [ ] Explain clustering, replication, load balancing and failover.
- [ ] Explain microservices, API gateway, service registry and message broker.
- [ ] Explain PostgreSQL constraints and their role in integrity.

## Exam Writing Strategy

**For a 3-mark answer:** Start with a precise definition, write two or three scoring points, and add a short example or small comparison table when useful.

**For a 6-mark answer:** Define the concept, explain its components or steps in order, draw a labelled diagram, give a correct SQL/example, and finish with a relevant comparison, benefit or limitation.

**How to draw diagrams by hand:**
1. Give every diagram a clear title.
2. Use rectangles for entities/components and diamonds for ER relationships where appropriate.
3. Mark cardinalities (`1`, `N`, `M`) clearly.
4. Use arrows for direction or sequence, not decoration.
5. Keep names consistent with the written answer and briefly explain the diagram.

> **Technical note:** SQL examples are written for PostgreSQL where vendor-specific behavior matters. Some query plans, locking details and performance choices depend on data distribution, indexes, PostgreSQL configuration and version. For examination answers, explain the concept and state the relevant assumption.
