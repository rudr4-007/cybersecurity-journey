# SQL, Relational Databases, DBMS Concepts and Database Security

## Relational model

A relational database stores data in relations (tables) containing rows and columns. A primary key uniquely identifies a row; a foreign key references a key in another table. Constraints enforce data integrity: NOT NULL, UNIQUE, CHECK, PRIMARY KEY and FOREIGN KEY. Normalisation reduces update anomalies; denormalisation may improve read performance but increases consistency complexity.

## SQL fundamentals

```sql
SELECT id, email FROM users WHERE active = TRUE ORDER BY id LIMIT 20;
INSERT INTO users (email, active) VALUES ('user@example.test', TRUE);
UPDATE users SET active = FALSE WHERE id = 42;
DELETE FROM sessions WHERE expires_at < CURRENT_TIMESTAMP;
```

Learn SELECT, INSERT, UPDATE, DELETE, JOIN, GROUP BY, HAVING, subqueries, CTEs, window functions, views, indexes and transactions. Always use explicit columns rather than `SELECT *` in stable application code.

## Joins

- INNER JOIN: matching rows on both sides.
- LEFT JOIN: all left rows plus matching right rows.
- RIGHT/FULL OUTER JOIN: analogous inclusion where supported.
- CROSS JOIN: Cartesian product.

Incorrect joins can duplicate rows or omit records. Understand key cardinality and NULL behaviour.

## Transactions and ACID

Atomicity, consistency, isolation and durability describe transaction properties. Isolation levels influence anomalies such as dirty reads, non-repeatable reads and phantoms. Locks, MVCC and deadlocks affect performance and correctness. Use transactions for operations that must succeed/fail together. Retry deadlocked transactions carefully and avoid retrying non-idempotent side effects without an idempotency design.

## Indexes and query planning

Indexes speed selected reads but add storage and write overhead. Composite index column order matters. Use `EXPLAIN`/query plans to understand scans, joins, estimates and index usage. A slow query can be caused by missing index, bad selectivity estimates, poor query structure, locking or resource saturation.

## SQL injection

SQL injection occurs when untrusted input changes SQL syntax because code builds a query through string concatenation or unsafe formatting. The primary defence is parameterised queries/prepared statements. Stored procedures are safe only when dynamic SQL inside them is parameterised. Input allowlists are useful for identifiers that cannot be parameterised (e.g. sort column), but must be strict.

Python example:

```python
cursor.execute('SELECT id FROM users WHERE email = %s', (email,))
```

Placeholder syntax varies by database driver. Never concatenate untrusted strings into SQL. Use least-privilege database accounts and avoid returning detailed database errors to users.

## Database security

Use authentication, role-based access, row/column-level security where suitable, encryption in transit, encryption at rest, secrets management, audit logging, patching, backups and tested recovery. Separate application, migration, reporting and admin accounts. Restrict database network exposure. Protect backups with access controls and retention policy.

## NoSQL and MongoDB concepts

Document stores represent nested data as documents. MongoDB query operators and aggregation pipelines are powerful; accepting arbitrary client-supplied query objects can create NoSQL injection or authorization bypass. Validate schema, construct query objects server-side, enforce tenant/user scope, restrict operators, use least privilege and keep server versions patched. Do not pass raw user JSON directly into a database filter.

## MySQL, PostgreSQL and SQL Server

Each DBMS has different type systems, procedural languages, authentication, role management, backup and logging behaviour. Learn vendor-specific least privilege, TLS, auditing, connection management and secure configuration from the official docs.
