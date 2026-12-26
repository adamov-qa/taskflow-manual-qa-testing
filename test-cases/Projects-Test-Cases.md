# Projects Test Cases

## TC-PROJ-001: Create a project with valid data

**Priority:** High

**Type:** Positive

**Preconditions:** The user is logged in.

**Test Steps:**
1. Navigate to the Projects page.
2. Enter "QA Test Project" as the project name.
3. Enter "Project for manual testing" as the description.
4. Submit the form.

**Expected Result:**
The project is created successfully and displayed in the projects list.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-PROJ-002: Create a project without a name

**Priority:** High

**Type:** Negative

**Preconditions:** The user is logged in.

**Test Steps:**
1. Navigate to the Projects page.
2. Leave the project name empty.
3. Enter a valid description.
4. Attempt to submit the form.

**Expected Result:**
Validation prevents project creation.
No new project is displayed.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-PROJ-003: Create a project without a description

**Priority:** Medium

**Type:** Positive

**Preconditions:** The user is logged in.

**Test Steps:**
1. Navigate to the Projects page.
2. Enter "Project Without Description" as the project name.
3. Leave the description empty.
4. Submit the form.

**Expected Result:**
The project is created successfully without a description.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-PROJ-004: Create a project with whitespace-only name

**Priority:** High

**Type:** Negative

**Preconditions:** The user is logged in.

**Test Steps:**
1. Navigate to the Projects page.
2. Enter only spaces in the project name field.
3. Enter a valid description.
4. Attempt to submit the form.

**Expected Result:**
The application rejects the whitespace-only name.
No new project is created.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-PROJ-005: Verify project persistence after page refresh

**Priority:** High

**Type:** Positive

**Preconditions:** The user has created a project.

**Test Steps:**
1. Navigate to the Projects page.
2. Verify that the created project is displayed.
3. Refresh the browser page.
4. Observe the projects list.

**Expected Result:**
The project remains visible with the correct name and description.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-PROJ-006: Delete an existing project

**Priority:** High

**Type:** Positive

**Preconditions:** A disposable test project exists.

**Test Steps:**
1. Navigate to the Projects page.
2. Locate the test project.
3. Click the Delete button.
4. Confirm the deletion.
5. Refresh the page.

**Expected Result:**
The project is deleted successfully and is no longer displayed.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-PROJ-007: Cancel project deletion

**Priority:** Medium

**Type:** Positive

**Preconditions:** A test project exists.

**Test Steps:**
1. Navigate to the Projects page.
2. Locate the test project.
3. Click the Delete button.
4. Cancel the confirmation dialog.

**Expected Result:**
The deletion is cancelled.
The project remains available.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-PROJ-008: Open the task board of a project

**Priority:** High

**Type:** Positive

**Preconditions:** The user has created a project.

**Test Steps:**
1. Navigate to the Projects page.
2. Locate an existing project.
3. Click the View Tasks button.
4. Observe the displayed task board.

**Expected Result:**
The application opens the selected project's task board.
The correct project name is displayed.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-PROJ-009: Verify project isolation between users

**Priority:** High

**Type:** Negative / Security

**Preconditions:**
Two regular test user accounts exist.
User A has created a uniquely named project.

**Test Steps:**
1. Log in as User A.
2. Verify that the project is displayed.
3. Log out.
4. Log in as User B.
5. Navigate to the Projects page.

**Expected Result:**
User B cannot see User A's project.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-PROJ-010: Verify empty projects list

**Priority:** Medium

**Type:** Positive

**Preconditions:**
The user is logged in with an account that has no projects.

**Test Steps:**
1. Navigate to the Projects page.
2. Observe the projects list.

**Expected Result:**
No projects are displayed.
An appropriate empty-state message is shown.
The application remains functional.

**Actual Result:** Pending

**Status:** Not Executed