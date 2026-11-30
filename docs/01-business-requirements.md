# Business Requirements – Com Que Ha Thanh Restaurant Website

[← Back to overview](../README.md)

| | |
|---|---|
| Project | Com Que Ha Thanh restaurant website |
| Author | Nguyen Ngoc Tien |
| Version | 1.0 – May 2026 |

## 1. Background

Com Que Ha Thanh serves traditional home-style Hanoi dishes (rice, soups, braised and fried dishes, seasonal specials) for dine-in and delivery. Its customers are mainly local residents and office workers.

Promotion, table bookings and orders were handled manually by phone or in person. This made it hard to:

- reach customers who look for restaurants and menus online;
- keep menu, prices and availability up to date;
- record bookings and orders accurately and see their status.

## 2. Business objectives

| ID | Objective |
|---|---|
| BO-01 | Present the restaurant brand, menu and contact details online |
| BO-02 | Let customers order online for dine-in or delivery and pay by cash or bank transfer (VietQR) |
| BO-03 | Let customers book a table in advance and let staff approve bookings |
| BO-04 | Give staff and the owner one admin area to manage menu, tables, bookings, orders and users |
| BO-05 | Give the owner basic reports (revenue, orders, customers) and Excel export |

## 3. Stakeholders

| Stakeholder | Interest |
|---|---|
| Restaurant owner (Admin) | More customers, accurate orders and bookings, revenue overview |
| Staff | Clear list of orders and bookings to process during service |
| Customers | Easy menu browsing, quick ordering and booking, convenient payment |
| Developer | Clear, testable requirements |

## 4. Scope

### In scope

| Module | Functions |
|---|---|
| Account management | Register, log in, log out, forgot password with email OTP, update profile; admin adds, updates, deletes accounts and assigns roles |
| Menu | View menu by category, search by keyword, view dish details; staff add, edit, delete dishes and switch dish availability (categories are managed in the database in this version) |
| Tables & reservations | Customer books a table; admin/staff approve or reject bookings, add tables, update table status, delete tables |
| Cart & orders | Add to cart, change quantity, remove items, checkout (dine-in / delivery, cash / VietQR); staff view and filter orders, update status, confirm payment and export orders to Excel |
| Reports | Dashboard cards and reports on revenue, orders and customers |

### Out of scope (this version)

Delivery tracking and shipper management · automatic payment confirmation from the bank · loyalty points and promotions · multi-branch support.

## 5. Content requirements

| Content | Fields |
|---|---|
| Restaurant introduction | Overview, cuisine style, mission, services (dine-in, delivery, booking), opening hours, address |
| Dish | Name, category, price, image, description, availability (available / out of stock) |
| Category | Starters, snacks, main dishes, seafood, others |
| Cart / order | Dish name and image, quantity, unit price, line total, order total, order type, delivery address (delivery orders) |
| Reservation | Customer name and phone, date and time, number of guests, special requests |
| Contact | Address, hotline, support email, opening hours, social media links |

## 6. Business rules

| ID | Rule |
|---|---|
| BR-01 | Username, email and phone number must each be unique per account |
| BR-02 | Phone numbers have 10 digits and start with 0 |
| BR-03 | A password-reset OTP has 6 digits, expires after 10 minutes and allows at most 5 wrong attempts |
| BR-04 | Only logged-in customers can order or book a table; guests can only browse |
| BR-05 | A reservation cannot be in the past, and a table cannot be booked twice for the same date and time |
| BR-06 | A booking deposit is optional; if paid, it must be at least 200,000 VND |
| BR-07 | Delivery orders require an address; dine-in orders choose an available table |
| BR-08 | Order total = sum of (unit price × quantity) of all items; every order has a unique order number |
| BR-09 | New orders and reservations start as *Pending*; only staff/admin can change their status |
| BR-10 | Dishes marked *out of stock* stay visible on the menu but cannot be added to the cart |
| BR-11 | Order status only moves forward (Pending → Confirmed → Preparing → Ready → Completed, or Cancelled); completed or cancelled orders and reservations can no longer be changed |
| BR-12 | A dish that appears in any order cannot be deleted; it is set to *out of stock* instead |
| BR-13 | The number of guests in a booking must be between 1 and the capacity of the selected table |
| BR-14 | An order can be marked *Completed* only after staff confirm the payment (cash received or transfer found on the bank statement) |
| BR-15 | The order number is assigned when checkout opens and is used as the VietQR transfer note |
| BR-16 | Table status follows the process: new booking → *Reserved*; dine-in order → *Occupied*; reservation or dine-in order completed / cancelled → *Available* |

## 7. Non-functional requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Performance | Log in in ≤ 3 seconds; checkout in ≤ 5 seconds; OTP email sent within 1 minute |
| NFR-02 | Security | Passwords stored hashed; database access through prepared statements (PDO) to prevent SQL injection; role-based access to admin pages |
| NFR-03 | Usability | Consistent colours (dark green #1b5e38, bronze gold #c9a227) and fonts (Playfair Display, Be Vietnam Pro); confirmation before every delete |
| NFR-04 | Compatibility | Responsive layout for desktop and mobile |
| NFR-05 | Data integrity | An order and its items are saved in one transaction |

## 8. Assumptions and constraints

- Payment by VietQR shows a QR code with the amount and order number pre-filled; staff confirm the transfer against the bank statement (no bank integration in this version).
- OTP emails are sent through Gmail SMTP.
- The system runs on PHP 8 / MySQL 8 (XAMPP for development, shared hosting for deployment).
