# CGS 2545C – Database Concepts
**University of Central Florida | Fall 2024 | 3 Credits**

> Relational database design and implementation: SQL (DDL/DML/DCL), entity-relationship modeling, normalization through 3NF/BCNF, transactions, indexing, and stored procedures.

---

## 📋 Course Overview

CGS 2545C introduces the theory and practice of relational database systems. Students learn to design databases from requirements, normalize schemas to eliminate redundancy, and implement them using SQL. The course uses MySQL (or equivalent RDBMS) for all hands-on work.

---

## 🗂 Topics Covered

### Database Fundamentals
- **Database vs file system:** Data independence, ACID properties, concurrent access
- **DBMS architecture:** Query processor, storage manager, transaction manager, catalog manager
- **Three-schema architecture:** External (views), Conceptual (logical), Internal (physical)
- **Data independence:** Logical independence vs physical independence

### Entity-Relationship Modeling
- **Entities, attributes, relationships:** Strong vs weak entities; identifying relationships
- **Cardinality:** 1:1, 1:N, M:N relationships with crow's foot notation
- **Participation:** Total (mandatory) vs partial (optional)
- **Extended ER:** Generalization, specialization, aggregation
- **Converting ER to relational schema:** Mapping rules for all entity/relationship types

### Relational Model & SQL

**DDL (Data Definition Language):**
```sql
CREATE TABLE orders (
    order_id    INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    order_date  DATE NOT NULL,
    total_amt   DECIMAL(10,2),
    status      ENUM('pending','shipped','delivered') DEFAULT 'pending',
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
        ON DELETE RESTRICT ON UPDATE CASCADE
);
CREATE INDEX idx_order_date ON orders(order_date);
```

**DML (Data Manipulation Language):**
```sql
-- Aggregation with GROUP BY and HAVING
SELECT c.last_name, c.first_name, COUNT(o.order_id) AS num_orders,
       SUM(o.total_amt) AS total_spent
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id
HAVING total_spent > 1000
ORDER BY total_spent DESC;

-- Subquery
SELECT * FROM products
WHERE product_id IN (
    SELECT product_id FROM order_items
    WHERE quantity > (SELECT AVG(quantity) FROM order_items)
);

-- Correlated subquery
SELECT e.name, e.salary
FROM employees e
WHERE e.salary > (
    SELECT AVG(salary) FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

**DCL (Data Control Language):**
```sql
CREATE USER 'app_user'@'localhost' IDENTIFIED BY 'SecureP@ss!';
GRANT SELECT, INSERT, UPDATE ON ecommerce.* TO 'app_user'@'localhost';
REVOKE DELETE ON ecommerce.* FROM 'app_user'@'localhost';
```

### Normalization
- **1NF:** Atomic values, no repeating groups
- **2NF:** No partial dependencies (all non-key attributes depend on entire PK)
- **3NF:** No transitive dependencies (non-key attributes don't depend on other non-key attributes)
- **BCNF:** Every determinant is a candidate key
- **Decomposition:** Lossless-join and dependency-preserving decompositions

**Example normalization:**
```
Unnormalized: Order(OrderID, CustomerName, CustomerEmail, ProductName, ProductPrice, Qty)

1NF: Already atomic ✓
2NF: Split to Orders + OrderItems (remove partial dependency ProductName→ProductPrice)
3NF: Split to Customers (remove transitive CustomerName→CustomerEmail)

Final: Customers(CustomerID, Name, Email)
       Orders(OrderID, CustomerID, OrderDate)
       Products(ProductID, Name, Price)
       OrderItems(OrderID, ProductID, Qty)
```

### Transactions & Concurrency
- **ACID properties:** Atomicity, Consistency, Isolation, Durability
- **Transaction states:** Active → Partially committed → Committed / Aborted
- **Concurrency problems:** Lost update, dirty read, non-repeatable read, phantom read
- **Isolation levels:** READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, SERIALIZABLE
- **Locking:** Shared (S) and exclusive (X) locks; two-phase locking (2PL)
- **Deadlock detection:** Wait-for graph; victim selection and rollback

### Stored Procedures & Triggers
```sql
DELIMITER //
CREATE PROCEDURE GetCustomerOrders(IN cust_id INT)
BEGIN
    SELECT o.order_id, o.order_date, o.total_amt
    FROM orders o
    WHERE o.customer_id = cust_id
    ORDER BY o.order_date DESC;
END //
DELIMITER ;

-- Trigger for audit trail
CREATE TRIGGER after_salary_update
AFTER UPDATE ON employees
FOR EACH ROW
    INSERT INTO audit_log(emp_id, old_salary, new_salary, changed_at)
    VALUES (OLD.emp_id, OLD.salary, NEW.salary, NOW());
```

---

## 🔐 Security Relevance

SQL injection is consistently in the OWASP Top 10. Understanding SQL deeply enables both attack and defense:

```sql
-- Vulnerable code (concatenated query):
"SELECT * FROM users WHERE username='" + input + "'"

-- SQL Injection attack:
input = "' OR '1'='1' --"
-- Results in: SELECT * FROM users WHERE username='' OR '1'='1' --'
-- Returns ALL users!

-- Defense: Parameterized queries
PreparedStatement ps = conn.prepareStatement(
    "SELECT * FROM users WHERE username = ?");
ps.setString(1, userInput);
```

---

## 🎯 Career Relevance
SQL is a universal skill across every technical IT role. Database knowledge is required for: web application development, data analysis, backend engineering, and security (SQL injection attacks/defense). Directly relevant to **CompTIA Security+** (application security domain) and all developer/analyst certifications.

---

*UCF Information Technology Program | Fall 2024*
