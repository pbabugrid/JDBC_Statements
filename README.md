# Statement vs PreparedStatement (JDBC)

This project demonstrates the difference between **Statement** and **PreparedStatement** in Java JDBC.  
It also illustrates **SQL Injection vulnerability** when using Statement and how PreparedStatement prevents it.

The project connects to a MySQL database running in Docker using **DriverManager**.

---

## Difference Between Statement and PreparedStatement

| Feature | Statement | PreparedStatement |
|--------|--------|--------|
| Query Compilation | Compiled every execution | Compiled once |
| Parameters | String concatenation | Uses placeholders (?) |
| SQL Injection | Vulnerable | Prevented |
| Performance | Slower | Faster |
| Security | Low | High |

---

## Database Setup

Create a database and table.

```sql
CREATE DATABASE demo_db;

USE demo_db;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50),
    password VARCHAR(50)
);

INSERT INTO users(username,password) VALUES
('admin','admin123'),
('user','user123');