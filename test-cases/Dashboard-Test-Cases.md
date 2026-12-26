# Dashboard Test Cases

## TC-DASH-001: Verify dashboard loads successfully

**Priority:** High

**Type:** Positive

**Preconditions:** The user is logged in.

**Test Steps:**
1. Navigate to the Dashboard page.
2. Observe the page content.

**Expected Result:**
The Dashboard loads successfully.
All statistics cards are displayed.
No errors are displayed.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-DASH-002: Verify total projects count

**Priority:** High

**Type:** Functional

**Preconditions:** The user has exactly three projects.

**Test Steps:**
1. Navigate to the Projects page.
2. Verify that three projects exist.
3. Navigate to the Dashboard.
4. Observe the Projects counter.

**Expected Result:**
The Projects counter displays 3.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-DASH-003: Verify active tasks count

**Priority:** High

**Type:** Functional

**Preconditions:** The user has exactly two active tasks.

**Test Steps:**
1. Navigate to the Tasks page.
2. Verify that two active tasks exist.
3. Navigate to the Dashboard.
4. Observe the Active Tasks counter.

**Expected Result:**
The Active Tasks counter displays 2.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-DASH-004: Verify completed tasks count

**Priority:** High

**Type:** Functional

**Preconditions:** The user has exactly two completed tasks.

**Test Steps:**
1. Navigate to the Tasks page.
2. Verify that two completed tasks exist.
3. Navigate to the Dashboard.
4. Observe the Completed Tasks counter.

**Expected Result:**
The Completed Tasks counter displays 2.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-DASH-005: Verify dashboard with no data

**Priority:** Medium

**Type:** Boundary

**Preconditions:** The user has no projects or tasks.

**Test Steps:**
1. Log in with an empty test account.
2. Navigate to the Dashboard.
3. Observe all statistics counters.

**Expected Result:**
Projects displays 0.
Active Tasks displays 0.
Completed Tasks displays 0.
No errors are displayed.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-DASH-006: Verify dashboard after creating a project

**Priority:** High

**Type:** Functional

**Preconditions:** The user is logged in.

**Test Steps:**
1. Navigate to the Dashboard.
2. Record the current Projects count.
3. Navigate to the Projects page.
4. Create a new project.
5. Return to the Dashboard.
6. Observe the Projects counter.

**Expected Result:**
The Projects counter increases by 1.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-DASH-007: Verify dashboard after completing a task

**Priority:** High

**Type:** Functional

**Preconditions:** The user has at least one active task.

**Test Steps:**
1. Navigate to the Dashboard.
2. Record the Active and Completed Tasks counts.
3. Navigate to the Tasks page.
4. Complete one active task.
5. Return to the Dashboard.
6. Observe both task counters.

**Expected Result:**
The Active Tasks counter decreases by 1.
The Completed Tasks counter increases by 1.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-DASH-008: Verify dashboard after deleting a task

**Priority:** High

**Type:** Functional

**Preconditions:** The user has at least one active task.

**Test Steps:**
1. Navigate to the Dashboard.
2. Record the Active Tasks count.
3. Navigate to the Tasks page.
4. Delete one active task.
5. Return to the Dashboard.
6. Observe the Active Tasks counter.

**Expected Result:**
The Active Tasks counter decreases by 1.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-DASH-009: Verify dashboard data isolation

**Priority:** High

**Type:** Security

**Preconditions:**
Two regular test accounts exist.
Account A has three projects and two active tasks.
Account B has one project and no tasks.

**Test Steps:**
1. Log in with Account A.
2. Navigate to the Dashboard.
3. Verify the statistics.
4. Log out.
5. Log in with Account B.
6. Navigate to the Dashboard.
7. Verify the statistics.

**Expected Result:**
Account A displays only its own statistics.
Account B displays only its own statistics.
Data from other users is not displayed.

**Actual Result:** Pending

**Status:** Not Executed

---

## TC-DASH-010: Verify dashboard responsiveness

**Priority:** Medium

**Type:** UI

**Preconditions:** The user is logged in.

**Test Steps:**
1. Navigate to the Dashboard.
2. Open browser Developer Tools.
3. Enable responsive device mode.
4. Set the viewport width to 375 pixels.
5. Observe the layout.
6. Repeat at 768 and 1440 pixels.

**Expected Result:**
All statistics cards remain visible and readable.
Navigation remains functional.
No unintended horizontal scrolling occurs.
The layout adapts to different screen sizes.

**Actual Result:** Pending

**Status:** Not Executed