# 🏢 Real Estate Management System (MySQL)

A comprehensive relational database system designed from scratch to manage core real estate operations, including property inventory, client profiles, agent tracking, deal transactions, and financial payment processing.

This project demonstrates robust relational database design principles, multi-table `JOIN` operations, aggregate financial reporting, and strict foreign key referential integrity in MySQL.

---

## 🛠️ Tech Stack & Skills Demonstrated
* **Database Management System:** MySQL / MySQL Workbench
* **Database Design:** Entity-Relationship (ER) modeling, Primary/Foreign Keys, `ENUM` constraints, cascading deletes (`ON DELETE CASCADE`)
* **SQL Queries & Operations:** 
  * Multi-table `INNER JOIN` operations with table aliases
  * String manipulation using `CONCAT()`
  * Aggregate functions (`SUM`, `COUNT`) combined with `GROUP BY` and `WHERE` filtering
  * Chronological database cleanup and setup scripts

---

## 📊 Database Schema Architecture

The system consists of **5 interconnected tables** structured to prevent dependency errors and maintain transactional integrity:

1. **`properties` Table:** Manages real estate listings, addresses, property types, room counts, pricing, and availability status.
2. **`clients` Table:** Stores prospective buyers and tenants' personal details, contact info, and client classifications.
3. **`agents` Table:** Tracks real estate agents managing deals, contact details, and individual commission rates.
4. **`transactions` Table:** The core transaction engine linking properties, clients, and agents for sales or leases with agreed amounts.
5. **`payments` Table:** Handles financial tracking linked directly to specific real estate transactions via foreign keys.

---

## 🚀 Getting Started & Installation

To set up and run this database locally:

1. Open your MySQL environment (such as MySQL Workbench).
2. Execute the complete setup script below to create the database, tables with proper cleanup guards, sample data, and analytical queries.

```sql
-- Create and use the database
CREATE DATABASE IF NOT EXISTS real_estate_db;
USE real_estate_db;

-- Drop tables in reverse order of creation to prevent foreign key errors
DROP TABLE IF EXISTS payments;
DROP TABLE IF EXISTS transactions;
DROP TABLE IF EXISTS agents;
DROP TABLE IF EXISTS clients;
DROP TABLE IF EXISTS properties;

-- 1. Properties Table
CREATE TABLE properties (
    property_id INT AUTO_INCREMENT PRIMARY KEY,
    address VARCHAR(150) NOT NULL,
    city VARCHAR(50) NOT NULL,
    property_type ENUM('Apartment', 'House', 'Commercial', 'Land') NOT NULL,
    bedrooms INT,
    bathrooms INT,
    price DECIMAL(12, 2) NOT NULL,
    status ENUM('Available', 'Pending', 'Sold', 'Rented') DEFAULT 'Available',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 2. Clients Table
CREATE TABLE clients (
    client_id INT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    phone VARCHAR(20) NOT NULL,
    client_type ENUM('Buyer', 'Tenant', 'Both') NOT NULL,
    registered_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 3. Agents Table
CREATE TABLE agents (
    agent_id INT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    phone VARCHAR(20) NOT NULL,
    commission_rate DECIMAL(4, 2) DEFAULT 2.50,
    hired_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 4. Transactions Table
CREATE TABLE transactions (
    transaction_id INT AUTO_INCREMENT PRIMARY KEY,
    property_id INT NOT NULL,
    client_id INT NOT NULL,
    agent_id INT NOT NULL,
    transaction_type ENUM('Sale', 'Lease') NOT NULL,
    agreed_amount DECIMAL(12, 2) NOT NULL,
    transaction_date DATE NOT NULL,
    FOREIGN KEY (property_id) REFERENCES properties(property_id) ON DELETE CASCADE,
    FOREIGN KEY (client_id) REFERENCES clients(client_id) ON DELETE CASCADE,
    FOREIGN KEY (agent_id) REFERENCES agents(agent_id) ON DELETE CASCADE
);

-- 5. Payments Table
CREATE TABLE payments (
    payment_id INT AUTO_INCREMENT PRIMARY KEY,
    transaction_id INT NOT NULL,
    amount DECIMAL(12, 2) NOT NULL,
    payment_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    payment_method ENUM('Bank Transfer', 'Cash', 'Mortgage', 'Mobile Money') NOT NULL,
    payment_status ENUM('Pending', 'Completed', 'Failed') DEFAULT 'Completed',
    FOREIGN KEY (transaction_id) REFERENCES transactions(transaction_id) ON DELETE CASCADE
);

-- --- SAMPLE DATA INSERTION ---

INSERT INTO properties (address, city, property_type, bedrooms, bathrooms, price, status) VALUES
('124 Kenyatta Avenue', 'Nairobi', 'Apartment', 2, 2, 12500000.00, 'Available'),
('14 Nyali Links Road', 'Mombasa', 'House', 4, 3, 28000000.00, 'Sold'),
('88 Milimani Estate', 'Kisumu', 'House', 3, 2, 9500000.00, 'Available'),
('5 Westlands Commercial Park', 'Nairobi', 'Commercial', NULL, 2, 45000000.00, 'Available');

INSERT INTO clients (first_name, last_name, email, phone, client_type) VALUES
('James', 'Omondi', 'james.omondi@email.com', '+254711223344', 'Buyer'),
('Fatma', 'Hassan', 'fatma.hassan@email.com', '+254722334455', 'Tenant');

INSERT INTO agents (first_name, last_name, email, phone, commission_rate) VALUES
('Grace', 'Njoroge', 'grace.njoroge@realestate.com', '+254733445566', 3.00),
('Kevin', 'Otieno', 'kevin.otieno@realestate.com', '+254744556677', 2.50);

INSERT INTO transactions (property_id, client_id, agent_id, transaction_type, agreed_amount, transaction_date) VALUES
(2, 1, 1, 'Sale', 27500000.00, '2026-07-20');

INSERT INTO payments (transaction_id, amount, payment_method, payment_status) VALUES
(1, 27500000.00, 'Bank Transfer', 'Completed');
📈 Core Analytical Reports & SQL Queries
The system features production-grade analytical queries designed to extract operational metrics:

1. Active Transactions Report (Multi-Table Joins)
Combines client names, property addresses, cities, deal types, agreed amounts, and handling agents into a single operational view:

SQL
SELECT 
    t.transaction_id,
    CONCAT(c.first_name, ' ', c.last_name) AS client_name,
    p.address AS property_address,
    p.city,
    t.transaction_type,
    t.agreed_amount,
    CONCAT(a.first_name, ' ', a.last_name) AS handled_by_agent,
    t.transaction_date
FROM transactions t
JOIN clients c ON t.client_id = c.client_id
JOIN properties p ON t.property_id = p.property_id
JOIN agents a ON t.agent_id = a.agent_id;
2. Revenue Summary Report (Aggregations & Grouping)
Calculates total earnings and transaction volume categorized by payment methods:

SQL
SELECT 
    payment_method,
    COUNT(payment_id) AS total_transactions,
    SUM(amount) AS total_revenue
FROM payments
WHERE payment_status = 'Completed'
GROUP BY payment_method;
3. Available Properties Report (Filtering)
Isolates real estate listings currently ready on the market:

SQL
SELECT 
    property_id,
    address,
    city,
    property_type,
    bedrooms,
    bathrooms,
    price,
    status
FROM properties
WHERE status = 'Available';
💡 Key Learnings & Takeaways
Referential Integrity: Enforcing strict foreign keys guarantees that child records (like transactions and payments) cannot exist without valid parent entities.

Complex Data Retrieval: Leveraging table aliases and string functions (CONCAT) transforms fragmented normalized table structures into clean, executive-ready reports.

Data Aggregation: Using GROUP BY alongside aggregate functions (SUM, COUNT) allows real estate agencies to seamlessly audit revenue channels.

