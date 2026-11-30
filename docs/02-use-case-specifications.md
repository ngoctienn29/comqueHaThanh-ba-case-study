# Use Case Specifications

[← Back to overview](../README.md)

## 1. Actors

| Actor | Description |
|---|---|
| Guest | Visitor who is not logged in |
| Customer | Registered user who orders food and books tables (inherits Guest) |
| Staff | Restaurant employee who processes orders and bookings |
| Admin | Restaurant owner; inherits Staff and also manages user accounts |
| Email service *(secondary)* | Sends the password-reset OTP |
| VietQR *(secondary)* | Generates bank-transfer QR codes for orders and deposits |

## 2. Use case catalogue

| ID | Use case | Primary actor | Priority |
|---|---|---|---|
| UC-AC-01 | Register | Guest | High |
| UC-AC-02 | Log in | Guest, Staff, Admin | High |
| UC-AC-03 | Log out | Customer, Staff, Admin | Medium |
| UC-AC-04 | Reset forgotten password (OTP) | Customer | High |
| UC-AC-05 | Add account | Admin | Medium |
| UC-AC-06 | Update account | Admin | Medium |
| UC-AC-07 | Delete account | Admin | Low |
| UC-MN-01 | View menu | Guest, Customer | High |
| UC-MN-02 | Add dish | Admin, Staff | High |
| UC-MN-03 | Edit dish | Admin, Staff | High |
| UC-MN-04 | Delete dish | Admin, Staff | Medium |
| UC-RS-01 | Book a table | Customer | High |
| UC-RS-02 | Approve or reject reservation | Admin, Staff | High |
| UC-RS-03 | Add table | Admin, Staff | Medium |
| UC-RS-04 | Update table status | Admin, Staff | Medium |
| UC-RS-05 | Delete table | Admin, Staff | Low |
| UC-OD-01 | Add dish to cart | Customer | High |
| UC-OD-02 | Update cart | Customer | High |
| UC-OD-03 | Checkout and pay | Customer | High |
| UC-OD-04 | Update order status and confirm payment | Admin, Staff | High |

Extension and supporting use cases shown on the diagrams (search / filter dishes, set dish availability, pay deposit or order by VietQR, view my orders, filter orders, export to Excel, update profile, reports) are covered inside the related specifications. The key flows are specified below; the course report (in Vietnamese) contains all 20 specifications.

---

## UC-AC-01 Register

| | |
|---|---|
| **Actor** | Guest |
| **Goal** | Create a customer account to order and book tables |
| **Preconditions** | The guest has no account |
| **Postconditions** | A new account with role *customer* is saved |

**Main flow**
1. Guest selects **Register**.
2. System shows the form: username, email, full name, phone number (optional), password, confirm password.
3. Guest fills in the form and submits.
4. System validates the data (BR-01, BR-02, password rules).
5. System hashes the password and saves the account.
6. System confirms successful registration.

**Exceptions**
- 4a. Username, email or phone number already used → system names the duplicated field; guest corrects it.
- 4b. Missing required field, passwords do not match, password shorter than 6 characters or invalid phone number → system shows the error; guest corrects it.

---

## UC-AC-02 Log in

| | |
|---|---|
| **Actor** | Guest |
| **Preconditions** | The user has an account |
| **Postconditions** | A session is created and the user is redirected according to role |

**Main flow**
1. User opens the login page and enters username **or** email and password.
2. System checks the credentials against the stored password hash.
3. System creates a session and redirects: customer → home page, staff/admin → admin dashboard.

**Alternative flow**
- 1a. User selects *Forgot password?* → UC-AC-04 (extends Log in).

**Exceptions**
- 2a. Empty field → "Please fill in all fields".
- 2b. Wrong username/email or password → one generic error message, user tries again.

---

## UC-AC-04 Reset forgotten password (OTP)

| | |
|---|---|
| **Actor** | Customer |
| **Preconditions** | The account exists; the email service is available |
| **Postconditions** | The password is replaced with a new hashed password |

**Main flow**
1. Customer selects **Forgot password** and enters the registered email or username.
2. System generates a 6-digit OTP valid for 10 minutes and emails it.
3. Customer enters the OTP.
4. System verifies the OTP.
5. Customer enters and confirms a new password.
6. System saves the new password and confirms.

**Alternative flow**
- 3a. Customer asks for a new OTP → a new code replaces the old one and the attempt counter resets.

**Exceptions**
- 1a. No matching account → error message.
- 4a. Wrong OTP → error; after 5 wrong attempts the customer must request a new OTP.
- 4b. OTP expired → customer must request a new OTP.

---

## UC-OD-03 Checkout and pay

| | |
|---|---|
| **Actor** | Customer · *VietQR (supporting)* |
| **Preconditions** | Customer is logged in; the cart has at least one dish |
| **Postconditions** | Order and order items are saved – status *Pending*, payment *Unpaid*; the cart is emptied; a dine-in table becomes *Occupied* |

**Main flow**
1. Customer opens the cart and selects **Checkout**.
2. System assigns an order number and shows the order summary and checkout form.
3. Customer chooses **dine-in** (select an available table) or **delivery** (enter address), enters name and phone and chooses the payment method.
4. Customer confirms the order.
5. System validates the data and saves the order and all items in one transaction, using the assigned order number.
6. System empties the cart and shows the confirmation page with the order number.

**Alternative flow**
- 3a. Customer chooses **bank transfer** (extension *Pay by VietQR*) → system shows a VietQR code with the amount and the order number as transfer note; the QR is shown again on the confirmation page while the order is unpaid.

**Exceptions**
- 5a. Missing name or phone, or missing address for a delivery order → error, customer corrects.
- 5b. Saving fails → transaction is rolled back, nothing is saved, error message is shown.

**Business rules:** BR-07, BR-08, BR-09, BR-15, BR-16.

---

## UC-OD-04 Update order status and confirm payment

| | |
|---|---|
| **Actor** | Staff (Admin inherits) |
| **Preconditions** | Actor is logged in; the order exists and is not *Completed* or *Cancelled* |
| **Postconditions** | New status (and payment status) saved; dine-in table released when the order ends |

**Main flow**
1. Actor opens **Order management**, optionally filters by dine-in / delivery, and opens an order.
2. System shows order details, payment method and payment status, and offers only the statuses that come after the current one.
3. Actor moves the order forward: Confirmed → Preparing → Ready.
4. Actor checks the payment (cash received, or a transfer with the order number on the bank statement) and selects **Confirm payment**; system sets payment status to *Paid*.
5. Actor sets the order to **Completed**; system saves it and releases the dine-in table.

**Alternative flow**
- 3a. Actor cancels the order (system asks for confirmation) → status *Cancelled*, dine-in table released.

**Exceptions**
- 5a. Order not yet paid → "Confirm payment before completing the order".
- 2a. Order already *Completed* or *Cancelled* → status is locked; no changes allowed.

**Business rules:** BR-11, BR-14, BR-16.
