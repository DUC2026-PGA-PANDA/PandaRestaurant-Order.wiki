# Entity Relationship Diagram (ERD)

## Overview

This ERD describes the database structure for a Telegram Restaurant Ordering Bot System. The system allows customers to browse menus, place orders, make payments, and track deliveries through Telegram.

## Entities

### Customer

Stores customer information.

| Field       | Type         | Description                |
| ----------- | ------------ | -------------------------- |
| customer_id | INT (PK)     | Unique customer identifier |
| telegram_id | VARCHAR(50)  | Telegram user ID           |
| name        | VARCHAR(100) | Customer name              |
| phone       | VARCHAR(20)  | Phone number               |
| address     | TEXT         | Delivery address           |

### Category

Stores food categories.

| Field         | Type         |
| ------------- | ------------ |
| category_id   | INT (PK)     |
| category_name | VARCHAR(100) |

### Menu

Stores menu items.

| Field       | Type          |
| ----------- | ------------- |
| menu_id     | INT (PK)      |
| category_id | INT (FK)      |
| menu_name   | VARCHAR(100)  |
| description | TEXT          |
| price       | DECIMAL(10,2) |

### Order

Stores customer orders.

| Field        | Type          |
| ------------ | ------------- |
| order_id     | INT (PK)      |
| customer_id  | INT (FK)      |
| payment_id   | INT (FK)      |
| delivery_id  | INT (FK)      |
| order_date   | DATETIME      |
| total_amount | DECIMAL(10,2) |
| status       | VARCHAR(20)   |

### Order_Detail

Stores ordered items.

| Field     | Type          |
| --------- | ------------- |
| detail_id | INT (PK)      |
| order_id  | INT (FK)      |
| menu_id   | INT (FK)      |
| quantity  | INT           |
| price     | DECIMAL(10,2) |

### Payment

Stores payment information.

| Field          | Type          |
| -------------- | ------------- |
| payment_id     | INT (PK)      |
| payment_method | VARCHAR(50)   |
| payment_status | VARCHAR(20)   |
| payment_date   | DATETIME      |
| amount         | DECIMAL(10,2) |

### Delivery

Stores delivery information.

| Field            | Type         |
| ---------------- | ------------ |
| delivery_id      | INT (PK)     |
| driver_name      | VARCHAR(100) |
| phone            | VARCHAR(20)  |
| delivery_address | TEXT         |
| delivery_status  | VARCHAR(20)  |

### Promotion

Stores discount campaigns.

| Field            | Type         |
| ---------------- | ------------ |
| promotion_id     | INT (PK)     |
| promo_name       | VARCHAR(100) |
| discount_percent | DECIMAL(5,2) |
| start_date       | DATE         |
| end_date         | DATE         |

### Order_Promotion

Links orders and promotions.

| Field        | Type     |
| ------------ | -------- |
| order_id     | INT (FK) |
| promotion_id | INT (FK) |

## Relationships

* Customer (1) → (N) Order
* Order (1) → (N) Order_Detail
* Menu (1) → (N) Order_Detail
* Category (1) → (N) Menu
* Payment (1) → (1) Order
* Delivery (1) → (N) Order
* Order (N) ↔ (N) Promotion (via Order_Promotion)

## ERD Diagram

```text
CUSTOMER ||-----o{ ORDER
ORDER ||-----o{ ORDER_DETAIL
MENU ||-----o{ ORDER_DETAIL
CATEGORY ||-----o{ MENU

PAYMENT ||-----|| ORDER
DELIVERY ||-----o{ ORDER

ORDER ||-----o{ ORDER_PROMOTION
PROMOTION ||-----o{ ORDER_PROMOTION
```

## Business Flow

1. Customer opens Telegram Bot.
2. Customer views available menu items.
3. Customer places an order.
4. System creates Order and Order_Detail records.
5. Customer completes payment.
6. Restaurant staff prepares the order.
7. Delivery staff delivers the order.
8. Order status is updated to Completed.
