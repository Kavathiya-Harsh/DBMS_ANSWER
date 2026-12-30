## Q16. What is a shard key? Why is its choice important?

A **shard key** is a column used to decide which server will store a particular record.

**Importance:**

1. Distributes data across different servers.
2. Prevents one server from getting too much data.
3. Helps find data quickly.
4. Improves database performance.

**Example:** `customer_id` is used to distribute customers across different servers.

---

## Q17. Name the Types of Partitioning.

There are **3 main types of partitioning:**

1. **Range Partitioning:** Divides data based on a range of values.
   - Example: Orders from January to March.

2. **List Partitioning:** Divides data based on a list of values.
   - Example: Customers from Gujarat, Maharashtra and Rajasthan.

3. **Hash Partitioning:** Divides data using a hash function.
   - Example: Distributing student records into 4 partitions.

---

## Q18. What is PostgreSQL? Name Two Key Features.

**PostgreSQL** is a free and open-source database management system used to store and manage data.

**Key Features:**

1. Supports SQL and ACID properties.
2. Supports advanced data types like JSON and arrays.
3. Supports indexes and views.
4. Supports multiple users accessing data at the same time.

---

## Q20. Differentiate Between JSON and JSONB in PostgreSQL.

| **JSON** | **JSONB** |
|---|---|
| Stores data in text format. | Stores data in binary format. |
| Keeps spaces and key order. | Does not keep spaces and key order. |
| Faster when inserting data. | Insertion may take more time. |
| Searching can be slower. | Searching is generally faster. |
| Limited indexing support. | Supports indexing. |

**Example:**

```sql
CREATE TABLE products (
    details JSON,
    searchable_details JSONB
);
```

---

## Q23. Define Microservices Architecture.

**Microservices architecture** means dividing a big application into small independent services. Each service performs a specific task.

**Features:**

1. Each service works independently.
2. Each service performs a specific task.
3. Services communicate using APIs.
4. Each service can be updated separately.

**Example:** An online shopping application has separate services for users, products, orders and payments.

---

## Q24. What is the Role of an API Gateway?

An **API Gateway** is a middle point between the client and different microservices.

**Functions:**

1. Sends requests to the correct service.
2. Checks user authentication.
3. Controls the number of requests.
4. Collects responses from different services.

**Flow:**

Client → API Gateway → Required Microservice → Response.

---

## Q25. Give Two Differences Between Monolithic and Microservices Architecture.

| **Monolithic Architecture** | **Microservices Architecture** |
|---|---|
| Entire application works as one unit. | Application is divided into small services. |
| Scaling the application usually requires scaling the whole application. | Individual services can be scaled separately. |
| Components are connected closely. | Services work independently. |
| Changes may require updating the whole application. | Changes can be made to individual services. |

---

## Q26. Differentiate Between a Super Key and a Candidate Key.

- **Super Key:** One or more columns that uniquely identify each row. It may contain extra columns.
- **Candidate Key:** A super key that does not contain any extra column.

**Example:**

If `student_id` uniquely identifies a student:

- `{student_id}` = Candidate Key.
- `{student_id, name}` = Super Key.

---

## Q27. Differentiate Between a Primary Key and a Foreign Key.

| **Primary Key** | **Foreign Key** |
|---|---|
| Uniquely identifies each row. | Connects two tables. |
| Cannot contain NULL values. | Can contain NULL values if allowed. |
| Does not allow duplicate values. | Can contain duplicate values. |
| A table has one primary key. | A table can have multiple foreign keys. |
| Maintains entity integrity. | Maintains referential integrity. |

**Example:**

- `Department(dept_id)` → Primary Key.
- `Employee(dept_id)` → Foreign Key.

---

## Q31. State the Condition for BCNF. How Does It Differ from 3NF?

**BCNF:** A table is in BCNF if every determinant is a super key.

**Difference:**

1. 3NF is less strict than BCNF.
2. BCNF is stricter than 3NF.
3. BCNF removes some data problems that may remain in 3NF.

---

## Q34. List the Steps of Query Processing.

There are **4 main steps:**

1. **Parsing:** Checks whether the SQL query is correct.
2. **Translation:** Converts the SQL query into an internal format.
3. **Optimization:** Finds the fastest way to execute the query.
4. **Execution:** Runs the query and gives the result.

**Flow:**

SQL Query → Parsing → Translation → Optimization → Execution → Result.

---

## Q35. What is Query Optimization? Why Is It Needed?

**Query optimization** means finding the fastest and best way to execute an SQL query.

**Why is it needed?**

1. Reduces query execution time.
2. Saves CPU and memory.
3. Reduces disk usage.
4. Improves database performance.

**Example:** Using an index to find data quickly instead of checking every row in a table.

---

## Q39. What is a Deadlock? State One Method to Handle It.

A **deadlock** occurs when two or more transactions wait for each other and cannot continue.

**Example:**

- T1 locks Row A and waits for Row B.
- T2 locks Row B and waits for Row A.
- Both transactions wait for each other.

**Handling Method – Detection and Recovery:**

The DBMS detects the deadlock, cancels one transaction and releases its locks.

---

## Q40. Differentiate Between a Shared Lock and an Exclusive Lock.

| **Shared Lock (S)** | **Exclusive Lock (X)** |
|---|---|
| Used to read data. | Used to update data. |
| Multiple transactions can read the same data. | Only one transaction can hold an exclusive lock on the same data. |
| Does not allow another transaction to get an exclusive lock. | Does not allow other transactions to get shared or exclusive locks. |

**Example:**

- Shared Lock: Two users can read the same account balance.
- Exclusive Lock: One user updates the account balance.
