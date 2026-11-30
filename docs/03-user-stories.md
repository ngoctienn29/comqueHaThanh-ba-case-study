# User Stories and Acceptance Criteria

[← Back to overview](../README.md)

Priority uses MoSCoW: **M** = Must have, **S** = Should have, **C** = Could have.

## Epics

| Epic | Description |
|---|---|
| E1 – Accounts | Register, log in, reset password, manage profile and users |
| E2 – Menu | Browse, search and manage dishes |
| E3 – Ordering | Cart, checkout, payment and order processing |
| E4 – Reservations | Book tables and process bookings |
| E5 – Reporting | Dashboard, reports and export |

## Backlog

| ID | Epic | User story | Priority |
|---|---|---|---|
| US-01 | E1 | As a **guest**, I want to register with my name, email and phone so that I can order food and book tables | M |
| US-02 | E1 | As a **user**, I want to log in and be taken to the right page for my role so that I can start working quickly | M |
| US-03 | E1 | As a **customer**, I want to reset my password with a code sent to my email so that I can recover my account without calling the restaurant | M |
| US-04 | E2 | As a **guest**, I want to browse dishes by category and search by name so that I can quickly find what I want to eat | M |
| US-05 | E2 | As **staff**, I want to mark a dish as out of stock so that customers cannot order it | M |
| US-06 | E2 | As an **admin**, I want to add and edit dishes with price and image so that the online menu matches the real one | M |
| US-07 | E3 | As a **customer**, I want to add dishes to a cart and change quantities so that I can build my order before paying | M |
| US-08 | E3 | As a **customer**, I want to choose dine-in or delivery and pay by cash or VietQR so that I can order the way that suits me | M |
| US-09 | E3 | As a **customer**, I want to see my order history and status so that I know when my food is ready | S |
| US-10 | E3 | As **staff**, I want to update order status step by step so that the kitchen and customers see the same progress | M |
| US-15 | E2 | As an **admin**, I want sold dishes to be kept rather than deleted so that past orders and revenue stay correct | M |
| US-16 | E3 | As **staff**, I want to confirm that an order has been paid so that revenue is correct and unpaid orders are not completed by mistake | M |
| US-11 | E4 | As a **customer**, I want to book a table for a date, time and number of guests so that I have a seat when I arrive | M |
| US-12 | E4 | As **staff**, I want to confirm or reject bookings so that no table is double-booked | M |
| US-13 | E5 | As an **admin**, I want to see revenue and order statistics so that I can follow how the business is doing | S |
| US-14 | E5 | As an **admin**, I want to export orders to Excel so that I can do my own analysis and bookkeeping | C |

## Acceptance criteria (selected stories)

### US-01 Register

```gherkin
Scenario: Successful registration
  Given I am on the Register page
  When I enter a unique username, unique email, a phone number "0912345678" and a password of at least 6 characters
  And I submit the form
  Then my account is created with role "customer"
  And I can log in with these credentials

Scenario: Duplicate email
  Given an account with email "an@example.com" already exists
  When I register with email "an@example.com"
  Then I see "Email is already in use"
  And no account is created

Scenario: Invalid phone number
  When I register with phone number "912345678"
  Then I see that the phone number must have 10 digits and start with 0
```

### US-03 Reset password with OTP

```gherkin
Scenario: Valid OTP
  Given I requested a password reset for my email
  When I enter the 6-digit code within 10 minutes
  Then I can set a new password

Scenario: Expired OTP
  Given my code was sent more than 10 minutes ago
  When I enter it
  Then I see "The OTP has expired, please request a new one"

Scenario: Too many wrong attempts
  Given I have entered a wrong code 5 times
  When I try again
  Then I must request a new OTP
```

### US-05 Out-of-stock dish

```gherkin
Scenario: Customer cannot order an out-of-stock dish
  Given staff marked "Canh chua ca hu" as out of stock
  When a customer views the menu
  Then the dish is shown with the label "Out of stock"
  And it cannot be added to the cart
```

### US-08 Checkout and payment

```gherkin
Scenario: Delivery order paid by VietQR
  Given I am logged in and my cart contains 2 dishes worth 120,000 VND
  When I choose "Delivery", enter my address and choose "Bank transfer"
  Then a VietQR code is shown with the amount 120,000 VND and my order number as the transfer note
  When I confirm the order
  Then an order with a unique order number is created with status "Pending"
  And my cart is emptied

Scenario: Delivery without address
  When I choose "Delivery" and leave the delivery address empty
  Then I see "Please enter a delivery address"
  And no order is created

Scenario: Order total
  Given my cart has 2 × 45,000 VND and 1 × 375,000 VND
  Then the order total is 465,000 VND
```

### US-10 Update order status

```gherkin
Scenario: Move an order forward
  Given an order is "Confirmed"
  When staff opens it
  Then only "Preparing", "Ready", "Completed" and "Cancelled" can be selected

Scenario: Completed order is locked
  Given an order is "Completed"
  When staff opens it
  Then the status field is hidden and the order is shown as locked

Scenario: Cancel needs confirmation
  When staff chooses "Cancelled" and clicks Update
  Then the system asks for confirmation before cancelling
```

### US-16 Confirm payment

```gherkin
Scenario: Complete an unpaid order
  Given an order is "Ready" and "Unpaid"
  When staff sets it to "Completed"
  Then I see "Confirm payment before completing the order"
  And the status stays "Ready"

Scenario: Confirm a bank transfer
  Given order ORD20261116101010123 was paid by VietQR
  And the bank statement shows a transfer with note "ORD20261116101010123"
  When staff clicks "Confirm payment"
  Then the payment status becomes "Paid"
  And the order appears in the dashboard revenue

Scenario: Dine-in table is released
  Given a dine-in order on table T01 is "Ready" and "Paid"
  When staff sets it to "Completed"
  Then table T01 becomes "Available"
```

### US-15 Keep sold dishes

```gherkin
Scenario: Delete a dish that has been ordered
  Given "Ga tre hap mam nhi" appears in at least one order
  When the admin deletes it
  Then the dish is not deleted
  And its status becomes "Out of stock"
  And the admin sees why it was kept

Scenario: Delete a dish that was never ordered
  Given a dish appears in no order
  When the admin deletes it and confirms
  Then the dish is removed from the menu
```

### US-11 Book a table

```gherkin
Scenario: Successful booking
  Given I am logged in
  When I book table T04 for 4 guests tomorrow at 18:00
  Then the booking is saved with status "Pending"

Scenario: Booking in the past
  When I choose yesterday's date
  Then I see "The date and time cannot be in the past"

Scenario: Table already booked
  Given table T04 has a pending or confirmed booking tomorrow at 18:00
  When I book table T04 tomorrow at 18:00
  Then I see "This table is already booked at this time"

Scenario: Deposit below minimum
  When I enter a deposit of 100,000 VND
  Then I see "Minimum deposit is 200,000 VND"

Scenario: Too many guests for the table
  Given table T04 seats 4 people
  When I book table T04 for 6 guests
  Then I see "Table T04 seats at most 4 guests"
  And no booking is created
```

### US-12 Confirm or reject booking

```gherkin
Scenario: Confirm a pending booking
  Given a booking is "Pending"
  When staff confirms it
  Then its status becomes "Confirmed"

Scenario: Completed booking is locked
  Given a booking is "Completed"
  Then staff cannot change its status
```
