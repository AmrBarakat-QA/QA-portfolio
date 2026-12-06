# SauceDemo Manual Testing

Manual testing of the login feature on [saucedemo.com](https://www.saucedemo.com), a demo e-commerce site.

## Summary

| Item | Details |
|---|---|
| Application | saucedemo.com |
| Feature tested | Login |
| Environment | Windows, Google Chrome |
| Test cases | 10 (9 passed, 1 failed) |
| Bugs reported | 2 |
| Tester | Amr Barakat |

## Test cases

| ID | Title | Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| TC001 | Login with valid username and password | 1. Open saucedemo.com<br>2. Enter `standard_user` in the Username field<br>3. Enter `secret_sauce` in the Password field<br>4. Click Login | The Products page opens | The Products page opens | Pass |
| TC002 | Login with an invalid username | 1. Open saucedemo.com<br>2. Enter `wrong_user` in the Username field<br>3. Enter `secret_sauce` in the Password field<br>4. Click Login | Error message: "Username and password do not match any user in this service" | Error message: "Username and password do not match any user in this service" | Pass |
| TC003 | Login with an invalid password | 1. Open saucedemo.com<br>2. Enter `standard_user` in the Username field<br>3. Enter `wrongpass` in the Password field<br>4. Click Login | Error message: "Username and password do not match any user in this service" | Error message: "Username and password do not match any user in this service" | Pass |
| TC004 | Login with both fields empty | 1. Open saucedemo.com<br>2. Leave the Username field empty<br>3. Leave the Password field empty<br>4. Click Login | Error message: "Epic sadface: Username is required" | Error message: "Epic sadface: Username is required" | Pass |
| TC005 | Login with an empty username only | 1. Open saucedemo.com<br>2. Leave the Username field empty<br>3. Enter `secret_sauce` in the Password field<br>4. Click Login | Error message: "Epic sadface: Username is required" | Error message: "Epic sadface: Username is required" | Pass |
| TC006 | Login with an empty password only | 1. Open saucedemo.com<br>2. Enter `standard_user` in the Username field<br>3. Leave the Password field empty<br>4. Click Login | Error message: "Epic sadface: Password is required" | Error message: "Epic sadface: Password is required" | Pass |
| TC007 | Login with a locked out user | 1. Open saucedemo.com<br>2. Enter `locked_out_user` in the Username field<br>3. Enter `secret_sauce` in the Password field<br>4. Click Login | Error message: "Epic sadface: Sorry, this user has been locked out" | Error message: "Epic sadface: Sorry, this user has been locked out" | Pass |
| TC008 | Login with only spaces as the username | 1. Open saucedemo.com<br>2. Enter spaces only in the Username field<br>3. Enter `secret_sauce` in the Password field<br>4. Click Login | Error message: "Epic sadface: Username and password do not match any user in this service" | Error message: "Epic sadface: Username and password do not match any user in this service" | Pass |
| TC009 | Login with a trailing space after the username | 1. Open saucedemo.com<br>2. Enter `standard_user ` (with a space at the end) in the Username field<br>3. Enter `secret_sauce` in the Password field<br>4. Click Login | The Products page opens | Error message: "Epic sadface: Username and password do not match any user in this service" | Fail (see BUG002) |
| TC010 | Click Back after a successful login | 1. Open saucedemo.com<br>2. Enter `standard_user` in the Username field<br>3. Enter `secret_sauce` in the Password field<br>4. Click Login<br>5. Click the browser Back button | The user is logged out and the login page opens | The user is logged out and the login page opens | Pass |

## Bug reports

### BUG001: Login error message is invisible (white text on white background)

| Field | Details |
|---|---|
| Severity | Major |
| Priority | High |
| Environment | Windows, Google Chrome |

**Description:** On the login page, the error message cannot be read unless the text is selected.

**Steps to reproduce:**
1. Open saucedemo.com
2. Enter an invalid username and password
3. Click Login
4. Look at the error message

**Expected result:** The error message is clearly visible and readable.

**Actual result:** The error message text is white on a white background. It is only visible when selected with the cursor.

### BUG002: Login fails when the username has a trailing space

| Field | Details |
|---|---|
| Severity | Minor |
| Priority | Low |
| Environment | Windows, Google Chrome |

**Description:** A valid username with a space at the end is rejected as an incorrect username. This may be intended behavior, so it is reported as a suggestion for review.

**Steps to reproduce:**
1. Open saucedemo.com
2. Enter `standard_user ` (with a space at the end) in the Username field
3. Enter `secret_sauce` in the Password field
4. Click Login

**Expected result:** The Products page opens.

**Actual result:** Error message: "Epic sadface: Username and password do not match any user in this service".

## Severity and priority

- **Severity** is how much the bug affects the product.
- **Priority** is how soon the bug should be fixed.
