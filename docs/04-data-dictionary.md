# Data Dictionary

[← Back to overview](../README.md)

![ERD](../assets/diagrams/erd.png)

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
| otp_attempts | TINYINT | Default 0 | Wrong OTP attempts (max 5) |
| role | ENUM | admin / staff / customer, default customer | Access role |
| created_at | TIMESTAMP | | Created time |

## categories

| Column | Type | Constraint | Description |
|---|---|---|---|
| id | INT | PK | Category ID |
| name | VARCHAR(100) | Not null | Category name |
| description | TEXT | | Description |
| image | VARCHAR(255) | | Image path |
| display_order | INT | Default 0 | Order on the menu |

## menu_items

| Column | Type | Constraint | Description |
|---|---|---|---|
| id | INT | PK | Dish ID |
| category_id | INT | FK → categories.id | Category |
| name | VARCHAR(100) | Not null | Dish name |
| description | TEXT | | Ingredients and taste |
| price | DECIMAL(10,2) | Not null | Price (VND) |
| image | VARCHAR(255) | | Image path |
| is_available | BOOLEAN | Default true | Available / out of stock |
| display_order | INT | Default 0 | Order in category |

## tables

| Column | Type | Constraint | Description |
|---|---|---|---|
| id | INT | PK | Table ID |
| table_number | VARCHAR(10) | Unique, not null | Table code, e.g. T04 |
| capacity | INT | Not null | Number of seats |
| status | ENUM | available / occupied / reserved / maintenance | Current table status |
| location | VARCHAR(50) | | Area in the restaurant |

## reservations

| Column | Type | Constraint | Description |
|---|---|---|---|
| id | INT | PK | Reservation ID |
| user_id | INT | FK → users.id (set null on delete) | Customer who booked |
| table_id | INT | FK → tables.id | Booked table |
| reservation_date | DATE | Not null | Date |
| reservation_time | TIME | Not null | Time |
| number_of_guests | INT | Not null | Guests |
| customer_name / customer_phone / customer_email | VARCHAR | Name and phone not null | Contact details at booking time |
| special_requests | TEXT | | e.g. corner table, birthday |
| deposit | DECIMAL(10,2) | Default 0 | Deposit (0 or ≥ 200,000 VND) |
| status | ENUM | pending / confirmed / completed / cancelled | Booking status |

## orders

| Column | Type | Constraint | Description |
|---|---|---|---|
| id | INT | PK | Order ID |
| user_id | INT | FK → users.id | Customer |
| table_id | INT | FK → tables.id | Table (dine-in) |
| reservation_id | INT | FK → reservations.id | Linked booking, if any |
| order_type | ENUM | dine_in / takeaway / delivery | Order type (the website uses dine_in and takeaway = delivery to an address) |
| order_number | VARCHAR(20) | Unique, not null | e.g. ORD20260531090417856; also the VietQR transfer note |
| customer_name / customer_phone / customer_email | VARCHAR | | Contact details |
| delivery_address | VARCHAR(255) | Required for takeaway | Delivery address |
| total_amount | DECIMAL(10,2) | Not null | Sum of order items |
| status | ENUM | pending / confirmed / preparing / ready / completed / cancelled | Processing status |
| payment_status | ENUM | unpaid / paid / partial | Set to *paid* by staff after checking cash or the bank statement; required before *completed* |
| payment_method | VARCHAR(50) | | cash / bank_transfer |
| notes | TEXT | | Customer note |
| created_at / updated_at | TIMESTAMP | | Created and last status update |

## order_items

| Column | Type | Constraint | Description |
|---|---|---|---|
| id | INT | PK | Line ID |
| order_id | INT | FK → orders.id (cascade delete) | Order |
| menu_item_id | INT | FK → menu_items.id | Dish |
| quantity | INT | Default 1 | Quantity |
| price | DECIMAL(10,2) | Not null | Unit price at order time |
| subtotal | DECIMAL(10,2) | Not null | price × quantity |
| special_instructions | TEXT | | e.g. less spicy |
