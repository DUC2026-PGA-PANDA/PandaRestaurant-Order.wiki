# Designing the Enterprise Database Schema

## Introduction

The Enterprise Database Schema defines the structure of the database used by the Telegram Restaurant Ordering Bot System. The schema is designed to support customer management, menu management, order processing, payment handling, delivery tracking, promotions, and administrative operations.

## Database Design Objectives

* Maintain data consistency and integrity
* Eliminate data redundancy through normalization
* Support scalable business operations
* Enable efficient querying and reporting
* Provide secure access to business data

---

## Core Entities

### Customer

Stores customer information collected from Telegram users.

| Column       | Data Type    | Constraint  |
| ------------ | ------------ | ----------- |
| customer_id  | INT          | Primary Key |
| telegram_id  | VARCHAR(50)  | Unique      |
| full_name    | VARCHAR(100) | Not Null    |
| phone_number | VARCHAR(20)  |             |
| address      | TEXT         |             |
| created_at   | TIMESTAMP    |             |

---

### Category

Groups menu items into categories.

| Column        | Data Type    | Constraint  |
| ------------- | ------------ | ----------- |
| category_id   | INT          | Primary Key |
| category_name | VARCHAR(100) | Not Null    |

---

### Menu

Stores restaurant products.

| Column      | Data Type                       | Constraint  |
| ----------- | ------------------------------- | ----------- |
| menu_id     | INT                             | Primary Key |
| category_id | INT                             | Foreign Key |
| menu_name   | VARCHAR(100)                    | Not Null    |
| description | TEXT                            |             |
| price       | DECIMAL(10,2)                   | Not Null    |
| image_url   | VARCHAR(255)                    |             |
| status      | ENUM('Available','Unavailable') |             |

---

### Orders

Stores customer orders.

| Column       | Data Type     | Constraint  |
| ------------ | ------------- | ----------- |
| order_id     | INT           | Primary Key |
| customer_id  | INT           | Foreign Key |
| order_date   | DATETIME      |             |
| total_amount | DECIMAL(10,2) |             |
| order_status | VARCHAR(30)   |             |

---

### Order_Details

Stores individual items within an order.

| Column     | Data Type     | Constraint  |
| ---------- | ------------- | ----------- |
| detail_id  | INT           | Primary Key |
| order_id   | INT           | Foreign Key |
| menu_id    | INT           | Foreign Key |
| quantity   | INT           |             |
| unit_price | DECIMAL(10,2) |             |
| subtotal   | DECIMAL(10,2) |             |

---

### Payment

Stores payment transactions.

| Column         | Data Type     | Constraint  |
| -------------- | ------------- | ----------- |
| payment_id     | INT           | Primary Key |
| order_id       | INT           | Foreign Key |
| payment_method | VARCHAR(50)   |             |
| payment_status | VARCHAR(30)   |             |
| amount         | DECIMAL(10,2) |             |
| payment_date   | DATETIME      |             |

---

### Delivery

Stores delivery information.

| Column           | Data Type    | Constraint  |
| ---------------- | ------------ | ----------- |
| delivery_id      | INT          | Primary Key |
| order_id         | INT          | Foreign Key |
| delivery_address | TEXT         |             |
| delivery_status  | VARCHAR(30)  |             |
| assigned_driver  | VARCHAR(100) |             |
| delivery_date    | DATETIME     |             |

---

### Promotion

Stores promotional campaigns.

| Column              | Data Type    | Constraint  |
| ------------------- | ------------ | ----------- |
| promotion_id        | INT          | Primary Key |
| promotion_name      | VARCHAR(100) |             |
| discount_percentage | DECIMAL(5,2) |             |
| start_date          | DATE         |             |
| end_date            | DATE         |             |

---

### Admin

Stores administrative users.

| Column        | Data Type    | Constraint  |
| ------------- | ------------ | ----------- |
| admin_id      | INT          | Primary Key |
| username      | VARCHAR(50)  | Unique      |
| password_hash | VARCHAR(255) |             |
| role          | VARCHAR(30)  |             |

---

## Relationship Model

```text
Customer 1 ---- N Orders

Orders 1 ---- N Order_Details

Menu 1 ---- N Order_Details

Category 1 ---- N Menu

Orders 1 ---- 1 Payment

Orders 1 ---- 1 Delivery

Orders N ---- N Promotion

Admin manages Menu, Orders, and Promotions
```

---

## Normalization

The schema follows database normalization principles:

### First Normal Form (1NF)

* Atomic column values
* No repeating groups

### Second Normal Form (2NF)

* Elimination of partial dependencies
* Full dependency on primary keys

### Third Normal Form (3NF)

* Elimination of transitive dependencies
* Improved maintainability

---

## Business Rules

1. A customer can place multiple orders.
2. Each order must belong to one customer.
3. An order contains one or more menu items.
4. A payment record is associated with one order.
5. A delivery record is associated with one order.
6. Promotions may apply to multiple orders.
7. Administrators can manage menus, orders, and promotions.

---

## Future Enhancements

* Inventory Management
* Customer Reviews
* Loyalty Program
* Multi-Branch Support
* Analytics Dashboard
* Real-Time Delivery Tracking

## Conclusion

The enterprise database schema provides a scalable and maintainable foundation for the Telegram Restaurant Ordering Bot System. The design supports operational efficiency, data integrity, and future business expansion.
