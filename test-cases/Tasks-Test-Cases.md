# Tasks Test Cases

## TC-TASK-001: Create a task with valid data

**Priority:** High

**Type:** Positive

**Preconditions:** The user is logged in and has an existing project.

**Test Steps:**
1. Navigate to the Projects page.
2. Open the task board of an existing project.
3. Enter "QA Test Task" as the task title.
4. Enter "Task for manual testing" as the description.
5. Submit the form.

**Expected Result:**
The task is created successfully and displayed in the task board.
The initial status is not_started.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-TASK-002: Create a task without a title

**Priority:** High

**Type:** Negative

**Preconditions:** The user is logged in.

**Test Steps:**
1. Navigate to the Task Board.
2. Leave the task title empty.
3. Enter a valid description.
4. Attempt to submit the form.

**Expected Result:**
Validation prevents task creation.
No new task is displayed.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-TASK-003: Create a task without a description

**Priority:** Medium

**Type:** Positive

**Preconditions:** The user is logged in.

**Test Steps:**
1. Navigate to the Task Board.
2. Enter "Task Without Description" as the title.
3. Leave the description empty.
4. Submit the form.

**Expected Result:**
The task is created successfully without a description.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-TASK-004: Create a task with whitespace-only title

**Priority:** High

**Type:** Negative

**Preconditions:** The user is logged in.

**Test Steps:**
1. Navigate to the Task Board.
2. Enter only spaces in the task title field.
3. Enter a valid description.
4. Attempt to submit the form.

**Expected Result:**
The application rejects the whitespace-only title.
No new task is created.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-TASK-005: Complete an existing task

**Priority:** High

**Type:** Positive

**Preconditions:** An incomplete test task exists.

**Test Steps:**
1. Navigate to the Task Board.
2. Locate the incomplete task.
3. Click the Complete button.
4. Observe the task status.

**Expected Result:**
The task status changes to completed.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-TASK-006: Delete an existing task

**Priority:** High

**Type:** Positive

**Preconditions:** A disposable test task exists.

**Test Steps:**
1. Navigate to the Task Board.
2. Locate the test task.
3. Click the Delete button.
4. Confirm the deletion.
5. Refresh the page.

**Expected Result:**
The task is deleted successfully.
The deleted task is no longer displayed.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-TASK-007: Cancel task deletion

**Priority:** Medium

**Type:** Positive

**Preconditions:** A test task exists.

**Test Steps:**
1. Navigate to the Task Board.
2. Locate the test task.
3. Click the Delete button.
4. Cancel the confirmation dialog.

**Expected Result:**
The deletion is cancelled.
The task remains available.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-TASK-008: Verify task persistence after page refresh

**Priority:** High

**Type:** Positive

**Preconditions:** A completed test task exists.

**Test Steps:**
1. Navigate to the Task Board.
2. Verify the task title, description and status.
3. Refresh the browser page.
4. Observe the task details.

**Expected Result:**
The task remains visible.
The title, description and completed status are preserved.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-TASK-009: Verify task isolation between users

**Priority:** High

**Type:** Negative / Security

**Preconditions:**
Two regular test user accounts exist.
User A has created a uniquely named task.

**Test Steps:**
1. Log in as User A.
2. Verify that the task is displayed.
3. Log out.
4. Log in as User B.
5. Navigate to the Task Board.

**Expected Result:**
User B cannot see User A's task.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-TASK-010: Verify task filtering by project

**Priority:** High

**Type:** Positive

**Preconditions:**
The user has two projects.
Project A and Project B contain different tasks.

**Test Steps:**
1. Navigate to the Projects page.
2. Open the task board of Project A.
3. Verify the displayed tasks.
4. Return to the Projects page.
5. Open the task board of Project B.
6. Verify the displayed tasks.

**Expected Result:**
Each project displays only its associated tasks.
Tasks from other projects are not displayed.

**Actual Result:** Pending

**Status:** Not Executed