# CNT 4714 – Enterprise Computing
**University of Central Florida | Spring 2026 | 3 Credits**

> Enterprise Java development covering multi-threaded applications, JDBC/MySQL database connectivity, Java Servlets, JSPs, and full-stack web application architecture. Four major projects.

---

## 📋 Course Overview

CNT 4714 covers the Java enterprise stack used in real-world backend systems. Students build progressively complex applications from desktop GUI tools to web-based multi-tier enterprise applications. Apache Tomcat is used as the servlet container and MySQL as the database.

---

## 🗂 Course Topics

- Java Swing GUI development
- Multi-threading and concurrency (synchronized methods, wait/notify, ExecutorService)
- JDBC (Java Database Connectivity) — connecting to and querying MySQL
- Connection pooling (c3p0 / HikariCP)
- Java Servlets and HTTP request/response lifecycle
- JavaServer Pages (JSPs) — MVC pattern with servlets as controllers
- Session management and cookies
- Deployment on Apache Tomcat 10.x

---

## 💻 Projects

### Project 1 – Multi-Threaded Bank Account Simulator | Score: 100/100
**Description:** Built a Java Swing desktop application simulating concurrent bank account transactions. Multiple threads (depositors and withdrawers) operated on shared account objects simultaneously. Implemented proper synchronization to prevent race conditions and deadlocks.

**Architecture:**
```
BankSimulator.java (main Swing GUI)
├── Account.java (synchronized deposit/withdraw methods)
├── Depositor.java (Runnable — generates random deposits)
├── Withdrawer.java (Runnable — generates random withdrawals)
└── TransactionLogger.java (thread-safe log to GUI textarea)
```

**Key implementation:**
```java
public class Account {
    private double balance;

    public synchronized void deposit(double amount) {
        balance += amount;
        System.out.printf("Deposit: $%.2f | Balance: $%.2f%n", amount, balance);
        notifyAll();
    }

    public synchronized void withdraw(double amount) throws InterruptedException {
        while (balance < amount) {
            wait(); // wait for sufficient funds
        }
        balance -= amount;
    }
}
```

**Skills:** Java threading (Thread, Runnable, synchronized, wait/notify), Swing GUI, race condition prevention

---

### Project 2 – JDBC Database Client | Score: 100/100
**Description:** Built a Java Swing application that connects to a MySQL database and allows users to execute arbitrary SQL queries. Featured a split interface: SQL input area on top, results table (JTable) on bottom, and connection configuration panel.

**Features implemented:**
- Connection properties loaded from external `.properties` file (host, port, db, user, password)
- Support for SELECT queries → results displayed in JTable with column headers
- Support for INSERT, UPDATE, DELETE, CREATE TABLE → row count feedback
- Error handling with user-friendly dialog boxes
- Query history navigation (up/down arrow keys)
- Multiple simultaneous database connections (tabbed interface)

**Database schema used (Bikestore):**
```sql
CREATE TABLE employees (
    emp_id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    department VARCHAR(50),
    salary DECIMAL(10,2),
    hire_date DATE
);
```

**Key JDBC code:**
```java
Properties props = new Properties();
props.load(new FileInputStream("db.properties"));
Connection conn = DriverManager.getConnection(
    props.getProperty("db.url"),
    props.getProperty("db.user"),
    props.getProperty("db.password")
);
Statement stmt = conn.createStatement();
ResultSet rs = stmt.executeQuery(sql);
// populate JTable from ResultSet metadata + data
```

---

### Project 3 – Connection Pooled Multi-User DB App | Score: 100/100
**Description:** Extended Project 2 with connection pooling (c3p0) to support multiple concurrent users efficiently. Implemented two user tiers (client users vs root/admin) with different permission levels and connection pools.

**Connection pool configuration:**
```java
ComboPooledDataSource cpds = new ComboPooledDataSource();
cpds.setDriverClass("com.mysql.cj.jdbc.Driver");
cpds.setJdbcUrl("jdbc:mysql://localhost:3306/bikestore");
cpds.setMinPoolSize(3);
cpds.setMaxPoolSize(20);
cpds.setMaxIdleTime(300);
```

**Two-tier access control:**
- **Client users:** SELECT queries only on allowed tables
- **Root users:** Full DDL/DML access, schema modification
- Login dialog validates credentials against `accounts` table before granting connection

---

### Project 4 – Servlet/JSP Web Application | Score: 100/115 → curved to full credit
**Description:** Deployed a multi-tier web application on Apache Tomcat. Built a full employee management system with servlets handling HTTP POST/GET requests and JSPs rendering the UI.

**Architecture (MVC pattern):**
```
Browser → HTTP Request
    → Servlet (Controller: validates input, calls DAO)
        → DAO layer (JDBC queries to MySQL)
            → JSP (View: renders results as HTML table)
```

**Servlets implemented:**
- `LoginServlet` — validates username/password, creates session
- `QueryServlet` — handles SQL queries, forwards ResultSet to JSP
- `LogoutServlet` — invalidates session, redirects to login

**JSP features:**
- JSTL tags (`<c:forEach>`, `<c:if>`, `<c:choose>`)
- Expression Language (`${employee.name}`)
- Dynamic HTML table generation from ResultSet

**Deployment:** WAR file packaged and deployed to Apache Tomcat 10.x; application accessible at `http://localhost:8080/project4/`

---

## 📊 Summary
| Project | Score |
|---------|-------|
| P1: Multi-threaded Bank Simulator | 100/100 |
| P2: JDBC Database Client | 100/100 |
| P3: Connection Pooled DB App | 100/100 |
| P4: Servlet/JSP Web App | 100/115 |
| **Overall** | See transcript |

---

## 🛠 Technologies Used
- Java 17 (Eclipse IDE)
- Java Swing (GUI)
- JDBC + MySQL Connector/J 8.x
- MySQL 8.x
- c3p0 Connection Pool
- Apache Tomcat 10.x
- Java Servlets (jakarta.servlet.*)
- JavaServer Pages (JSP) + JSTL
- HTML/CSS (view layer)
- Maven (dependency management)

---

## 🎯 Career Relevance
Understanding enterprise Java and database connectivity is foundational for backend and DevOps roles. The servlet/JSP work maps directly to understanding how web applications are architected — critical knowledge for web application penetration testing (OWASP Top 10 attacks like SQL injection, XSS, session hijacking all target exactly the components built in this course).

---

*UCF Information Technology Program | Spring 2026*
