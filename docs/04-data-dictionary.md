# Data Dictionary

[← Back to overview](../README.md)

![ERD](../assets/diagrams/erd.png)

Editable diagram sources: [erd.drawio](../assets/diagrams/source/erd.drawio) · [erd.dbml](../assets/diagrams/source/erd.dbml)

## users

| Column | Type | Constraint | Description |
|---|---|---|---|
| id | INT | PK, auto increment | User ID |
| username | VARCHAR(50) | Unique, not null | Login name |
| email | VARCHAR(100) | Unique, not null | Email, also used for OTP |
| password | VARCHAR(255) | Not null | Hashed password |
| full_name | VARCHAR(100) | Not null | Full name |
| phone | VARCHAR(20) | | Phone number (10 digits, starts with 0) |
| otp_code | VARCHAR(10) | | Current password-reset code |
| otp_expires_at | DATETIME | | OTP expiry time (10 minutes after sending) |
| otp_attempts | TINYINT | Not null, default 0 | Wrong OTP attempts (max 5) |
| role | ENUM | Not null (`admin` / `staff` / `customer`), default `customer` | Access role |
| created_at | TIMESTAMP | Not null | Created time |

## categories

| Column | Type | Constraint | Description |
|---|---|---|---|
| id | INT | PK, auto increment | Category ID |
| name | VARCHAR(100) | Not null | Category name |
| description | TEXT | | Description |
| image | VARCHAR(255) | | Image path |
| display_order | INT | Not null, default 0 | Order on the menu |
| created_at | TIMESTAMP | Not null | Created time |

## menu_items

| Column | Type | Constraint | Description |
|---|---|---|---|
| id | INT | PK, auto increment | Dish ID |
| category_id | INT | FK → `categories.id`, not null | Category |
| name | VARCHAR(100) | Not null | Dish name |
| description | TEXT | | Ingredients and taste |
| price | DECIMAL(10,2) | Not null | Price (VND) |
| image | VARCHAR(255) | | Image path |
| is_available | BOOLEAN | Not null, default `true` | Available / out of stock |
| display_order | INT | Not null, default 0 | Order in category |
| created_at | TIMESTAMP | Not null | Created time |

## tables

| Column | Type | Constraint | Description |
|---|---|---|---|
| id | INT | PK, auto increment | Table ID |
| table_number | VARCHAR(10) | Unique, not null | Table code, e.g. T04 |
| capacity | INT | Not null | Number of seats |
| status | ENUM | Not null (`available` / `occupied` / `reserved` / `maintenance`), default `available` | Current table status |
| location | VARCHAR(50) | | Area in the restaurant |
| created_at | TIMESTAMP | Not null | Created time |

## reservations

| Column | Type | Constraint | Description |
|---|---|---|---|
| id | INT | PK, auto increment | Reservation ID |
| user_id | INT | FK → `users.id` (`ON DELETE SET NULL`) | Customer who booked |
| table_id | INT | FK → `tables.id` (`ON DELETE RESTRICT`), not null | Booked table |
| reservation_date | DATE | Not null | Date |
| reservation_time | TIME | Not null | Time |
| number_of_guests | INT | Not null | Guests (`1 ≤ guests ≤ capacity`) |
| customer_name / customer_phone / customer_email | VARCHAR | Name and phone not null | Contact details at booking time |
| special_requests | TEXT | | e.g. corner table, birthday |
| deposit | DECIMAL(10,2) | Not null, default 0 | Deposit (`0` or `≥ 200,000 VND`) |
| status | ENUM | Not null (`pending` / `confirmed` / `completed` / `cancelled`), default `pending` | Booking status |
| created_at | TIMESTAMP | Not null | Created time |

## orders

| Column | Type | Constraint | Description |
|---|---|---|---|
| id | INT | PK, auto increment | Order ID |
| user_id | INT | FK → `users.id` | Customer |
| table_id | INT | FK → `tables.id` | Table (dine-in) |
| reservation_id | INT | FK → `reservations.id` | Linked booking, if any |
| order_type | ENUM | Not null (`dine_in` / `takeaway`) | Order type (`takeaway` = delivery to an address) |
| order_number | VARCHAR(20) | Unique, not null | e.g. `ORD20260531090417856`; also the VietQR transfer note |
| customer_name / customer_phone / customer_email | VARCHAR | Name and phone not null | Contact details |
| delivery_address | VARCHAR(255) | Required for takeaway | Delivery address |
| total_amount | DECIMAL(10,2) | Not null | Sum of order items |
| status | ENUM | Not null (`pending` / `confirmed` / `preparing` / `ready` / `completed` / `cancelled`) | Forward-only processing status |
| payment_status | ENUM | Not null (`unpaid` / `paid` / `partial`), default `unpaid` | Set to *paid* by staff after checking cash or the bank statement; required before *completed* |
| payment_method | ENUM | Not null (`cash` / `bank_transfer`) | Payment method |
| notes | TEXT | | Customer note |
| created_at / updated_at | TIMESTAMP | Not null | Created and last status update |

## order_items

| Column | Type | Constraint | Description |
|---|---|---|---|
| id | INT | PK, auto increment | Line ID |
| order_id | INT | FK → `orders.id` (`ON DELETE CASCADE`), not null | Order (`1..N`: every order has ≥ 1 item) |
| menu_item_id | INT | FK → `menu_items.id` (`ON DELETE RESTRICT`), not null | Dish (sold dishes switched to out-of-stock instead of deleted) |
| quantity | INT | Not null, default 1 | Quantity |
| price | DECIMAL(10,2) | Not null | Snapshot unit price at order time |
| subtotal | DECIMAL(10,2) | Not null | `price × quantity` |
| special_instructions | TEXT | | e.g. less spicy |
| created_at | TIMESTAMP | Not null | Created time |
