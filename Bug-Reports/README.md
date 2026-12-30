# Bug Reports – Software Testing Portfolio

This folder contains sample defect reports created during software testing activities.

## Bug Report Template

| Field | Description |
|---|---|
| Bug ID | Unique defect identification |
| Bug Title | Short defect description |
| Module | Application module |
| Severity | Critical / High / Medium / Low |
| Priority | P1 / P2 / P3 / P4 |
| Environment | Browser and operating system |
| Preconditions | Conditions before testing |
| Steps to Reproduce | Steps to reproduce the defect |
| Expected Result | Expected application behavior |
| Actual Result | Actual application behavior |
| Status | New / Open / Fixed / Retest / Closed |

## Sample Bug Report 1

**Bug ID:** BUG-001

**Bug Title:** Login allows submission with an empty password.

**Module:** Login

**Severity:** High

**Priority:** P1

**Environment:** Chrome Browser / Windows 11

**Preconditions:** User is on the login page.

**Steps to Reproduce:**
1. Open the login page.
2. Enter a valid username.
3. Leave the password field empty.
4. Click the Login button.

**Expected Result:**

The application should display a validation message requesting the password.

**Actual Result:**

Sample defect: The application submits the login request without a password.

**Status:** Open

## Sample Bug Report 2

**Bug ID:** BUG-002

**Bug Title:** Product quantity accepts zero value.

**Module:** Shopping Cart

**Severity:** Medium

**Priority:** P2

**Steps to Reproduce:**
1. Open the shopping cart.
2. Select a product.
3. Change the quantity to zero.
4. Click Update Cart.

**Expected Result:**

The application should prevent invalid quantities and display a validation message.

**Actual Result:**

Sample defect: The cart accepts a zero quantity.

**Status:** Open

## Important Note

These are illustrative sample defects for portfolio demonstration. They are not verified defects in a live application.
