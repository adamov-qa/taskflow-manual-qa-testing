
# Authentication Test Cases

## Test Information

- Application: TaskFlow
- Module: Authentication and Authorization
- Environment: Production (Netlify)
- Browser: Google Chrome
- Testing Type: Manual Testing
- Application URL: https://taskflow-student-app.netlify.app

---

## TC-AUTH-001: Register with valid credentials

**Priority:** High

**Type:** Positive

**Preconditions:**
- The user is not logged in.
- An unused email address is available.

**Test Steps:**
1. Open the application.
2. Navigate to the registration page.
3. Enter a valid full name.
4. Enter a valid email address.
5. Enter a valid password.
6. Submit the registration form.
7. Confirm the email address if required.

**Expected Result:**
The account is created successfully and the user can log in.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-AUTH-002: Register with an invalid email

**Priority:** Medium

**Type:** Negative

**Preconditions:** The user is on the registration page.

**Test Steps:**
1. Enter a valid full name.
2. Enter an invalid email address.
3. Enter a valid password.
4. Submit the registration form.

**Expected Result:**
Registration is prevented and a validation message is displayed.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-AUTH-003: Register with empty required fields

**Priority:** Medium

**Type:** Negative

**Preconditions:** The user is on the registration page.

**Test Steps:**
1. Leave all required fields empty.
2. Submit the registration form.

**Expected Result:**
Registration is prevented and required field validation is displayed.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-AUTH-004: Login with valid credentials

**Priority:** High

**Type:** Positive

**Preconditions:** An active test account exists.

**Test Steps:**
1. Open the login page.
2. Enter a valid registered email address.
3. Enter the correct password.
4. Click Login.

**Expected Result:**
The user is authenticated and redirected to the Dashboard.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-AUTH-005: Login with an incorrect password

**Priority:** High

**Type:** Negative

**Preconditions:** An active test account exists.

**Test Steps:**
1. Open the login page.
2. Enter a registered email address.
3. Enter an incorrect password.
4. Click Login.

**Expected Result:**
Authentication fails and an error message is displayed.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-AUTH-006: Login with an unregistered email

**Priority:** Medium

**Type:** Negative

**Preconditions:** The user is not logged in.

**Test Steps:**
1. Open the login page.
2. Enter an unregistered email address.
3. Enter a password.
4. Click Login.

**Expected Result:**
Authentication fails and access is denied.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-AUTH-007: Login with empty fields

**Priority:** Medium

**Type:** Negative

**Preconditions:** The user is on the login page.

**Test Steps:**
1. Leave the email and password fields empty.
2. Click Login.

**Expected Result:**
Login is prevented and required field validation is displayed.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-AUTH-008: Logout successfully

**Priority:** High

**Type:** Positive

**Preconditions:** The user is logged in.

**Test Steps:**
1. Navigate to the Dashboard.
2. Click Logout.

**Expected Result:**
The user session ends and the user is redirected to the login page.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-AUTH-009: Access protected page without authentication

**Priority:** High

**Type:** Negative

**Preconditions:** The user is not logged in.

**Test Steps:**
1. Open a private browser window.
2. Navigate directly to /dashboard.html.

**Expected Result:**
Access is denied and the user is redirected to the login page.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-AUTH-010: Access Admin Panel as a regular user

**Priority:** High

**Type:** Negative

**Preconditions:** The user is logged in with a regular user account.

**Test Steps:**
1. Navigate directly to /admin.html.
2. Observe the application behavior.

**Expected Result:**
Access to the Admin Panel is denied.
Administrative data is not displayed.

**Actual Result:** Pending

**Status:** Not Executed
