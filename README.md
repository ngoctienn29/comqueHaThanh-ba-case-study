# Restaurant Table Booking & Ordering System (Com Que Ha Thanh) · Business Analysis Case Study

> Individual course project, *Web Application Design & Implementation*, Thuong Mai University (May 2026).  
> **Nguyen Ngoc Tien** – Business Analyst & Developer

## Executive Summary

- **Problem Statement:** Traditional small restaurants relying on phone calls, paper notebooks and free-text bank transfers face three operational bottlenecks: busy phone lines during peak lunch/dinner hours, double-booked or over-capacity tables, and slow end-of-day payment reconciliation with no reliable daily revenue view.
- **Proposed Solution:** Designed and built a centralized web application (PHP 8 / MySQL) covering online menu browsing, capacity-checked table reservations, online ordering with pre-filled `order_number` VietQR transfers, staff payment confirmation and paid-order revenue reporting — then audited the finished build against the specification to close 6 of 9 identified gaps.
- **Expected Outcomes *(proposed targets for a real rollout, not measured live results)*:** Shift ≥ 30% of repeat takeaway/table bookings online within 3 months, eliminate exact-slot double bookings, cut daily bank-transfer reconciliation effort by ≥ 50%, and ensure 100% of dashboard revenue reflects verified paid orders.

### At a glance

| 4 user roles | 3 options evaluated | 20 use cases specified | 16 business rules | 16 user stories | 7-table 3NF ERD | 9 gaps found · 6 fixed |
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

## 4. Scope & Alternative Analysis

### 4.1 Solution Options Evaluation

Before committing to the MVP design, three implementation options for ordering and bank-transfer reconciliation were evaluated for a single-branch traditional restaurant with tight budget constraints:

| Option | Description | Business Fit | Cost | Complexity & Effort | Operational Risk | Verdict |
|---|---|---|---|---|---|---|
| **Option A – Static Menu + Phone/Cash Only** | Publish an online menu website; continue taking bookings and orders by phone and cash/manual bank transfer | Low – does not solve double bookings, missed peak calls or transfer matching | Very low | Low | High – manual errors and unverified revenue persist | Rejected |
| **Option B – Full Payment Gateway / Bank Webhook** | Integrate commercial gateway or auto-reconciliation webhook (VNPay / PayOS / SePay) to auto-mark orders paid | High – zero manual reconciliation | Medium–High (transaction/monthly fees + merchant KYC) | High (webhook security, retry & refund handling) | Medium – external dependency & fee margin impact | Deferred to Phase 2 |
| **Option C – Web App + Pre-filled Order-Code VietQR + Staff Confirmation** | Generate dynamic VietQR pre-filling exact `total_amount` and unique `order_number`; staff verify bank statement and click *Confirm payment* | **High** – eliminates free-text transfer ambiguity with zero transaction fee | **Low** (free VietQR API + self-hosted PHP/MySQL) | **Medium** – clean fit for MVP timeline | **Low** – controlled via BR-14 (cannot complete unpaid order) | **Selected (MVP)** |

**Decision rationale:** Option C resolves ~80% of the transfer-matching pain point without introducing gateway fees or merchant-approval overhead, while designing `orders.order_number` and `orders.payment_status` cleanly so Option B (webhook auto-reconciliation) can plug in seamlessly in Phase 2.

### 4.2 Scope Boundaries

**In scope (Phase 1 – MVP):** accounts (register, login, OTP password reset, profile, user management), menu (dishes, availability, search), cart and checkout with pre-filled VietQR, staff payment confirmation, tables and reservations, forward-only order processing, dashboard, reports and Excel export.

**Out of scope for MVP:** delivery tracking and shipper management, automated bank-webhook payment confirmation, promotions and loyalty points, multi-branch support, dish category CRUD.

## 5. Key business processes (To-Be)

BPMN 2.0 collaboration diagrams with two separate pools (**Customer** and **Com Que Ha Thanh** – Website & Staff lanes): solid arrows denote Sequence Flows within a pool; dashed arrows denote Message Flows between pools.

**Process 1 – Online order and payment**

![Online order and payment process](assets/diagrams/process-order.png)

Order status lifecycle:

```mermaid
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

## 12. Implementation Roadmap, Assumptions & Success Metrics

### 12.1 Phased Implementation Roadmap

| Phase | Goal | Key Deliverables | Dependencies / Decisions Needed |
|---|---|---|---|
| **Phase 1 – Core MVP *(Delivered & Audited)*** | Digitize menu, bookings, orders, VietQR transfer matching and verified revenue reporting | 4 core modules, 7-table 3NF DB, RBAC, 10-min OTP, pre-filled `order_number` VietQR, staff *Confirm payment*, 6 in-scope audit fixes | Complete |
| **Phase 2 – Controls & Automation *(Proposed)*** | Close remaining business-decision gaps (#7, #8, #9) and automate reconciliation | Overlap-window booking lock (90/120 min), scheduled no-show auto-cancel job, table soft-delete & user account lock, bank webhook integration (SePay/PayOS), configurable delivery fee | Owner sign-off on Q1–Q5 below |

### 12.2 Assumptions & Open Questions (Owner Decisions Required)

Because this was an individual course project without a live client, business policies below are explicitly logged as open decisions to confirm before any real deployment:

| # | Question for the owner | Why it matters |
|---|---|---|
| Q1 | How long does a standard table booking last (90 or 120 minutes)? | Required to block overlapping slots (Finding #7) |
| Q2 | What is the late-arrival grace period and deposit forfeiture policy? | Defines the no-show auto-cancel job and refund rule (Finding #8) |
| Q3 | What are the delivery zones and delivery fee rules? | Delivery address is currently free text with no fee calculation |
| Q4 | Should only the cashier/owner confirm payments, or any staff member? | Separation of duties for cash/transfer handling |
| Q5 | Should customers be allowed to self-cancel orders/bookings online? | Currently customers must call the restaurant to cancel |

### 12.3 Proposed Success Metrics *(Targets to Agree With Owner, Not Measured Results)*

| Metric | Formula | Data Source | Cadence | Proposed Target *(Assumption)* |
|---|---|---|---|---|
| **Online Order Share** | `Online orders ÷ Total daily orders × 100%` | `orders` vs POS/phone log | Monthly (first 3 months) | Reach ≥ 30% of takeaway/booking volume |
| **Bank-Transfer Reconciliation Time** | Avg minutes spent matching daily transfers at close | Staff operational log + `orders.order_number` | Weekly | Reduce by ≥ 50% vs manual free-text notes |
| **Exact-Slot Double-Booking Rate** | `Conflicting bookings ÷ Total confirmed bookings × 100%` | `reservations(table_id, reservation_date, reservation_time)` | Monthly | 0% exact-slot conflicts (and 0% overlap after Phase 2) |
| **Paid-Order Revenue Integrity** | `Completed orders with payment_status = 'paid' ÷ Completed orders` | `orders(status, payment_status)` | Continuous | 100% (enforced by BR-14) |
| **Checkout Completion Rate** | `Saved orders ÷ Checkout sessions started × 100%` | Web analytics / session log + `orders` | Bi-weekly | ≥ 75% completion |

## 13. Tools

| Area | Tools |
|---|---|
| Analysis & modelling | UML use case diagrams (Draw.io), swimlane process diagrams (BPMN notation), ERD in crow's foot notation (DBML / dbdiagram.io) |
| UI design | Low-fidelity wireframes for 11 screens |
| Build & data | PHP 8, MySQL 8 (PDO), HTML/CSS/JS, PHPMailer (OTP email), VietQR API, XAMPP |

---

*Contact: Nguyen Ngoc Tien · work.nguyenngoctien29@gmail.com*
