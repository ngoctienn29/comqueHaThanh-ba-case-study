# Restaurant Table Booking & Ordering System (Com Que Ha Thanh) · Business Analysis Case Study

> Individual course project, *Web Application Design & Implementation*, Thuong Mai University (May 2026).  
> **Nguyen Ngoc Tien** – Business Analyst & Developer

## Executive Summary

- **Problem:** A small traditional restaurant taking orders and bookings by phone and paper notebooks faces busy phone lines at lunch and dinner, double-booked or over-capacity tables, and slow end-of-day checking of bank transfers with no clear daily revenue view.
- **Approach:** I designed and built a web application in PHP 8 and MySQL covering online menu browsing, capacity-checked table booking, online ordering with pre-filled `order_number` VietQR transfers, staff payment confirmation and paid-order revenue reports. Afterward, I reviewed the finished site against the specification and fixed 6 of the 9 gaps found.
- **Target outcomes *(proposed for a real rollout, not measured live results)*:** Move at least 30% of repeat takeaway orders and table bookings online within 3 months, eliminate exact-slot double bookings, cut daily transfer-checking time in half, and ensure dashboard revenue only counts confirmed paid orders.

### At a glance

| 4 user roles | 3 options compared | 20 use cases specified | 16 business rules | 16 user stories | 7-table data model | 9 gaps found · 6 fixed |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|

| Document | What it contains |
|---|---|
| [Business Requirements](docs/01-business-requirements.md) | Objectives, stakeholders, scope, business rules, non-functional requirements, assumptions |
| [Use Case Specifications](docs/02-use-case-specifications.md) | Actors, use case catalogue and detailed specifications of the key flows |
| [User Stories & Acceptance Criteria](docs/03-user-stories.md) | Epics, prioritised stories (MoSCoW), Given/When/Then acceptance criteria |
| [Data Dictionary](docs/04-data-dictionary.md) | 7 tables, columns, constraints and status values |

---

## 1. Business context

| | |
|---|---|
| **Business** | Com Que Ha Thanh – home-style Hanoi dishes, dine-in and delivery, for local residents and office workers |
| **Problem** | Bookings and orders are taken by phone and written by hand; the menu is not online; transfers are checked by scrolling the banking app; the owner has no daily view of orders and revenue |
| **Goal** | One website that promotes the restaurant, takes orders and reservations online, and gives staff a single place to process them and see results |

## 2. Stakeholders and user roles

| Role | Needs | Main functions |
|---|---|---|
| **Guest** (not logged in) | See what the restaurant offers before visiting | Browse & search menu; register; log in |
| **Customer** (logged in) | Order or book quickly, pay conveniently, follow up | Browse menu, cart, checkout (cash / VietQR), table booking, order & booking history, profile |
| **Staff** | Process orders, payments and bookings during service | Update order status, confirm payments, approve bookings, manage tables and menu, reports |
| **Admin** (owner, inherits Staff) | Control the system and its users | Everything staff can do, plus user and role management |
| *Email service, VietQR* | *Supporting systems* | *Send password-reset OTP; generate bank-transfer QR codes* |

## 3. As-Is → To-Be

| As-Is (manual) | Pain point | To-Be (website) | Requirement |
|---|---|---|---|
| Customers phone to ask about dishes and prices | Busy line at peak hours, menu not visible online | Public menu by category with search, prices and *out of stock* labels | UC-MN-01, BR-10 |
| Staff write table bookings in a notebook | Double bookings, groups larger than the table | Online booking with slot and capacity checks; staff approve | UC-RS-01/02, BR-05, BR-13 |
| Orders taken by phone and written on paper | Wrong dishes or totals, lost orders | Cart and checkout; order and items saved together with a unique order number | UC-OD-01/03, BR-07, BR-08 |
| Customer transfers money with a free-text note | Hard to tell which transfer belongs to which order | VietQR with the amount and **order number** pre-filled; staff confirm payment against the bank statement | BR-14, BR-15 |
| Tables marked free/busy by memory | Tables shown busy after guests leave | Table status updated automatically by bookings and orders | BR-16 |
| Owner adds up the day from paper | No reliable revenue figure | Dashboard and reports based on paid orders; Excel export | US-13, US-14 |

## 4. Scope and options considered

### 4.1 Comparing payment and ordering options

Before building the MVP, I compared three realistic approaches for a single-branch restaurant with a small budget:

| Option | Idea | Fits the problem | Cost | Effort | Risk | Decision |
|---|---|---|---|---|---|---|
| **Option A: Online menu only** | Put the menu online, keep taking orders and bookings by phone and cash/manual transfer | Low - does not fix double bookings, busy phones or transfer matching | Very low | Low | High - manual mistakes and unclear revenue stay the same | Not chosen |
| **Option B: Paid payment gateway / auto webhook** | Connect a gateway or bank webhook (VNPay / PayOS / SePay) to confirm transfers automatically | High - no manual transfer checking | Medium to high (transaction or monthly fees) | High (webhook security, retries, refunds) | Medium - extra fees cut into small-restaurant margin | Planned for Phase 2 |
| **Option C: Web app with order-code VietQR + staff confirmation** | Generate a VietQR code with exact amount and `order_number` pre-filled; staff check the bank app and click *Confirm payment* | **High** - removes free-text transfer confusion with zero fee | **Low** (free VietQR API, self-hosted PHP/MySQL) | **Medium** - fits MVP scope | **Low** - controlled by BR-14 (cannot complete unpaid order) | **Chosen (MVP)** |

**Why Option C:** It removes most of the bank-transfer matching hassle without adding transaction fees, while keeping `orders.order_number` and `orders.payment_status` structured so automatic webhook confirmation (Option B) can be added cleanly in Phase 2.

### 4.2 Scope

**In scope (Phase 1 - MVP):** accounts (register, login, OTP password reset, profile, user management), menu (dishes, availability, search), cart and checkout with pre-filled VietQR, staff payment confirmation, tables and reservations, forward-only order status, dashboard, reports and Excel export.

**Out of scope for MVP:** delivery tracking and shipper management, automatic bank-webhook payment confirmation, promotions and loyalty points, multi-branch support, dish category CRUD.

## 5. Key business processes (To-Be)

BPMN 2.0 collaboration diagrams with two separate pools (**Customer** and **Com Que Ha Thanh** – Website & Staff lanes): solid arrows denote Sequence Flows within a pool; dashed arrows denote Message Flows between pools.

**Process 1 – Online order and payment**

![Online order and payment process](assets/diagrams/process-order.png)

Order status lifecycle:

```mermaid
%%{init: {"theme": "neutral"}}%%
stateDiagram-v2
  direction LR
  [*] --> Pending: Customer places order
  Pending --> Confirmed: Staff accepts
  Confirmed --> Preparing: Kitchen starts
  Preparing --> Ready: Dishes ready
  Ready --> Completed: Paid and served / delivered (dine-in: table → Available)
  Pending --> Cancelled: Cancelled (refund if prepaid)
  Confirmed --> Cancelled: Cancelled (refund if prepaid)
  Preparing --> Cancelled: Cancelled (refund if prepaid)
  Ready --> Cancelled: Cancelled (refund if prepaid)
  Completed --> [*]
  Cancelled --> [*]
```

Payment status is tracked separately (*Unpaid → Paid*). Staff may skip forward (e.g. Confirmed → Ready) but never move back, and an order can only be completed once it is paid.

**Process 2 – Table reservation**

![Table reservation process](assets/diagrams/process-reservation.png)

```mermaid
%%{init: {"theme": "neutral"}}%%
stateDiagram-v2
  direction LR
  [*] --> Pending: Customer submits booking (slot held by date/time)
  Pending --> Confirmed: Staff accepts (deposit verified if any)
  Pending --> Cancelled: Staff rejects (slot released, refund deposit if paid)
  Confirmed --> Seated: Guests arrive (table → Occupied)
  Seated --> Completed: Guests finish dining (table → Available)
  Confirmed --> Cancelled: No-show or customer cancels (slot released, apply deposit policy)
  Completed --> [*]
  Cancelled --> [*]
```

## 6. Use case model

![Use case overview](assets/diagrams/uc-overview.png)

Login is written as a precondition, not drawn as «include»; «extend» is used only for optional behaviour. Primary actors sit on the left; internal staff and external supporting systems (`Email Service`, `VietQR API`) sit on the right.

| Module | Use cases |
|---|---|
| Account | Register account · Log in · Reset password (OTP) «extend» Log in · Log out · Update profile · *Admin:* create / update / delete or deactivate account |
| Menu | View menu · Search / filter dishes «extend» View menu · *Staff:* add / edit dish · set availability · delete unsold dish |
| Tables & reservations | Book a table · Generate deposit VietQR «extend» Book a table · View my reservations · *Staff:* view reservation list · approve / reject · complete / cancel · add / edit table · update table status · delete unused table |
| Cart & orders | Add dish to cart · Update / remove cart items · Place order (Checkout) · Generate payment VietQR «extend» Checkout · View my orders & details · *Staff:* view order list & details · filter orders «extend» View order list · update order status · confirm payment |
| Reports | *Staff:* view revenue & order dashboard · filter sales report by date range «extend» Dashboard · export report to Excel «extend» Filter sales report |

<details>
<summary>Module use case diagrams</summary>

| Account | Menu |
|---|---|
| ![](assets/diagrams/uc-account.png) | ![](assets/diagrams/uc-menu.png) |
| **Tables & reservations** | **Cart & orders** |
| ![](assets/diagrams/uc-reservation.png) | ![](assets/diagrams/uc-cart-order.png) |
| **Reports & analytics** | |
| ![](assets/diagrams/uc-reports.png) | |

</details>

## 7. Data model

![ERD](assets/diagrams/erd.png)

7 tables in crow's foot notation. The cart lives in the user session, so it has no table; data is written to `orders` and `order_items` only when the customer places the order. Details in the [data dictionary](docs/04-data-dictionary.md).

## 8. Key business rules

| ID | Rule |
|---|---|
| BR-01 | Username, email and phone number must each be unique per account |
| BR-02 | Phone numbers have 10 digits and start with 0 |
| BR-03 | A password-reset OTP has 6 digits, expires after 10 minutes and allows at most 5 wrong attempts |
| BR-04 | Only logged-in customers can order or book a table; guests can only browse |
| BR-05 | A reservation cannot be in the past, and a table cannot be booked twice for the same date and time |
| BR-06 | A booking deposit is optional; if paid, it must be at least 200,000 VND |
| BR-07 | Delivery orders require an address; dine-in orders are linked to an available table |
| BR-08 | Order total = sum of (unit price × quantity); every order has a unique order number |
| BR-09 | New orders and reservations start as *Pending*; only staff/admin can change their status |
| BR-10 | *Out of stock* dishes stay visible on the menu but cannot be added to the cart |
| BR-11 | Order status only moves forward; completed or cancelled orders and reservations are locked |
| BR-12 | A dish that appears in any order cannot be deleted; it is set to *out of stock* instead |
| BR-13 | Guests per booking: from 1 up to the capacity of the selected table |
| BR-14 | An order can be marked *Completed* only after staff confirm the payment |
| BR-15 | The VietQR transfer note is the order number, so every transfer can be matched to one order |
| BR-16 | Future bookings are checked against `reservations(table_id, date, time)` rather than locking `tables.status` early; seating / dine-in order → *Occupied*, completed or cancelled → *Available* |

## 9. Traceability

| Business objective | Requirements | User stories | Verified by |
|---|---|---|---|
| BO-01 Show the menu online | UC-MN-01, BR-10 | US-04, US-05 | AC US-05 |
| BO-02 Take orders and payments online | UC-OD-01…04, BR-07, BR-08, BR-11, BR-14, BR-15 | US-07, US-08, US-09, US-10, US-16 | AC US-08, US-10, US-16 |
| BO-03 Take table bookings online | UC-RS-01/02, BR-05, BR-06, BR-13 | US-11, US-12 | AC US-11, US-12 |
| BO-04 One admin area for staff | UC-MN-02…04, UC-RS-03…05, UC-AC-05…07, BR-12, BR-16 | US-06, US-15 | AC US-15 |
| BO-05 Daily view of results | Reports, Excel export, BR-14 | US-13, US-14 | Revenue counts paid orders only |

## 10. From wireframe to product

| Wireframe | Final UI |
|---|---|
| ![](assets/wireframes/02-menu.jpg) | ![](assets/screenshots/05-menu.jpg) |
| ![](assets/wireframes/04-checkout.jpg) | ![](assets/screenshots/07-checkout-vietqr.jpg) |
| ![](assets/wireframes/06-reservation.jpg) | ![](assets/screenshots/09-reservation.jpg) |
| ![](assets/wireframes/10-admin-reservations.jpg) | ![](assets/screenshots/12-admin-reservations.jpg) |

All [wireframes](assets/wireframes/) and [screenshots](assets/screenshots/) are in the `assets` folder. Personal data in screenshots has been blurred.

## 11. Review findings and fixes

After building the system I walked every process end to end against the specification, logged the gaps as I would in a real project and fixed those within scope. Each fix was tested with valid, invalid and boundary cases from the acceptance criteria.

| # | Finding | Impact | Action | Status |
|---|---|---|---|---|
| 1 | No screen let staff mark an order as paid, while the dashboard counted only paid orders | Dashboard revenue was always 0 | Added *Confirm payment* for staff; *Completed* now requires a paid order | ✅ Fixed |
| 2 | VietQR transfer note was the same fixed text for every order | Transfers could not be matched to orders | Order number is assigned when checkout opens and used as the transfer note; QR shown again on the confirmation page | ✅ Fixed |
| 3 | Order status could be changed in any direction, including reopening completed or cancelled orders | Order history and revenue could be altered | Status only moves forward; completed / cancelled orders are locked; cancelling asks for confirmation | ✅ Fixed |
| 4 | Dine-in table stayed *Occupied* after the order finished | Free tables could not be selected | Table is released when a dine-in order is completed or cancelled | ✅ Fixed |
| 5 | Deleting a sold dish also deleted its order lines (cascading foreign key) | Sales history and revenue lost | Sold dishes are switched to *out of stock* instead of being deleted | ✅ Fixed |
| 6 | Guest count was not checked against table capacity | A 6-person group could book a 4-seat table | Server and form limit guests to the table's capacity | ✅ Fixed |
| 7 | Double booking is blocked only for the exact same time (18:00 vs 18:30 is allowed) | Two groups may arrive for one table | Agree a standard dining time with the owner, then block overlapping slots | Open – business decision |
| 8 | Booking page promises "cancelled automatically after 15 minutes late", but nothing does this | Customers are told a rule the system does not apply | Decide the no-show policy; add a scheduled job or remove the promise | Open – business decision |
| 9 | Deleting a table removes its past reservations; accounts cannot be locked | Lost booking history; abusive users cannot be blocked | RESTRICT foreign key or deactivate tables; add account status | Open |

## 12. Roadmap, assumptions and proposed metrics

### 12.1 Rollout plan

| Phase | Goal | Main deliverables | Waiting on |
|---|---|---|---|
| **Phase 1: Core MVP *(built and reviewed)*** | Move menu, table bookings, online orders, VietQR transfer matching and paid-order revenue onto one site | 4 core modules, 7-table database, RBAC, 10-min OTP, pre-filled `order_number` VietQR, staff *Confirm payment*, 6 review fixes | Done |
| **Phase 2: Controls and automation *(planned)*** | Close the 3 open gaps (#7, #8, #9) and automate transfer checks | Block overlapping booking windows (90 or 120 min), auto-cancel late no-shows, soft-delete tables and lock accounts, add bank webhook confirmation (SePay/PayOS), add delivery fee rules | Owner decisions Q1 to Q5 below |

### 12.2 Assumptions and open questions

Because this was an individual course project without a real client, these business rules would be confirmed with the restaurant owner before launch:

| # | Question for the owner | Why it matters |
|---|---|---|
| Q1 | How long does a table booking last (90 or 120 minutes)? | Needed to block overlapping bookings (Finding #7) |
| Q2 | How many minutes late counts as a no-show, and is the deposit refunded? | Defines the auto-cancel rule and deposit policy (Finding #8) |
| Q3 | What are the delivery zones and fees? | Delivery address is currently free text with no fee |
| Q4 | Can any staff member confirm payments, or only the cashier/owner? | Separation of duties for handling cash and transfers |
| Q5 | Should customers be able to cancel orders or bookings online? | Today they have to call the restaurant |

### 12.3 Proposed success metrics *(targets to agree with the owner, not measured results)*

| Metric | How to measure | Data source | Review period | Target *(proposed)* |
|---|---|---|---|---|
| **Online order share** | Online orders / total daily orders | `orders` vs counter/phone log | Monthly (first 3 months) | At least 30% of takeaway orders and bookings |
| **Transfer matching time** | Average minutes staff spend matching bank transfers at closing | Staff daily check + `orders.order_number` | Weekly | Cut by at least 50% compared to free-text notes |
| **Double-booking rate** | Conflicting table bookings / total confirmed bookings | `reservations` (`table_id`, `reservation_date`, `reservation_time`) | Monthly | 0% exact-slot conflicts (and 0% overlap in Phase 2) |
| **Paid-order revenue accuracy** | Completed orders marked `paid` / total completed orders | `orders` (`status`, `payment_status`) | Ongoing | 100% (enforced by BR-14) |
| **Checkout completion rate** | Saved orders / checkout sessions started | Web session log + `orders` | Every 2 weeks | At least 75% |

## 13. Tools

| Area | Tools |
|---|---|
| Analysis & modelling | UML use case diagrams (Draw.io), swimlane process diagrams (BPMN notation), ERD in crow's foot notation (DBML / dbdiagram.io) |
| UI design | Low-fidelity wireframes for 11 screens |
| Build & data | PHP 8, MySQL 8 (PDO), HTML/CSS/JS, PHPMailer (OTP email), VietQR API, XAMPP |

---

*Contact: Nguyen Ngoc Tien · work.nguyenngoctien29@gmail.com*
