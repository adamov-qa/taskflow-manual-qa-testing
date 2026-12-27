# TaskFlow - Exploratory Testing

## 1. Overview

**Application:** TaskFlow Student Manager

**Testing Type:** Exploratory Testing

**Tester:** Aleks Adamov

**Status:** Not Executed

## 2. Objective

The objective of exploratory testing is to discover
unexpected application behavior, usability issues,
functional defects, and security-related problems
that may not be covered by predefined test cases.

## 3. Testing Approach

- Session-based exploratory testing.
- Risk-based exploration.
- Positive and negative testing.
- Boundary value exploration.
- Error guessing.
- Usability evaluation.

## 4. Test Environment

- Application: TaskFlow Web Application
- Browsers: Google Chrome, Microsoft Edge
- Operating System: Windows 11
- Devices: Desktop and simulated mobile devices
- Backend: Supabase
- Environment URL: Pending verification

## 5. Exploratory Testing Charters

### ET-001: Authentication and Session Management

**Priority:** High

**Timebox:** 30 minutes

**Mission:**
Explore authentication functionality and identify
unexpected behavior related to user sessions.

**Areas to Explore:**

- Registration with unusual input.
- Login with invalid credentials.
- Empty authentication fields.
- Repeated login attempts.
- Browser refresh after login.
- Browser Back button after logout.
- Direct access to protected pages.
- Session behavior across multiple tabs.

**Findings:** Pending

**Status:** Not Executed

---

### ET-002: Project Management

**Priority:** High

**Timebox:** 30 minutes

**Mission:**
Explore project management functionality using
valid, invalid, and unexpected user input.

**Areas to Explore:**

- Empty project names.
- Whitespace-only input.
- Very long project names.
- Special characters.
- Duplicate project names.
- Repeated form submissions.
- Project deletion and cancellation.
- Data persistence after page refresh.

**Findings:** Pending

**Status:** Not Executed

---

### ET-003: Task Management

**Priority:** High

**Timebox:** 30 minutes

**Mission:**
Explore task creation, status changes, deletion,
and relationships between tasks and projects.

**Areas to Explore:**

- Empty task titles.
- Long task descriptions.
- Special characters in task fields.
- Duplicate task creation.
- Repeated status changes.
- Task deletion.
- Task filtering by project.
- Behavior after deleting an associated project.

**Findings:** Pending

**Status:** Not Executed

---

### ET-004: Dashboard and Data Consistency

**Priority:** High

**Timebox:** 20 minutes

**Mission:**
Explore dashboard statistics and verify consistency
between displayed information and application data.

**Areas to Explore:**

- Dashboard with no projects or tasks.
- Statistics after creating a project.
- Statistics after creating a task.
- Statistics after completing a task.
- Statistics after deleting a task.
- Statistics after deleting a project.
- Data consistency after page refresh.

**Findings:** Pending

**Status:** Not Executed

---

### ET-005: User Roles and Access Control

**Priority:** High

**Timebox:** 30 minutes

**Mission:**
Explore user permissions and verify that restricted
resources are protected from unauthorized access.

**Areas to Explore:**

- Regular user access to the Admin Panel.
- Direct navigation to protected URLs.
- Access to another test user's projects.
- Access to another test user's tasks.
- Authentication requirements.
- Visibility of administrative functionality.
- User data isolation.

**Findings:** Pending

**Status:** Not Executed

---

### ET-006: File Attachments

**Priority:** Medium

**Timebox:** 20 minutes

**Mission:**
Explore file attachment functionality and identify
unexpected behavior during file operations.

**Areas to Explore:**

- Uploading supported file types.
- Uploading empty files.
- Uploading large files within safe test limits.
- File names containing special characters.
- Uploading duplicate files.
- Downloading uploaded files.
- File access permissions.

**Findings:** Pending

**Status:** Not Executed

---

### ET-007: Usability and Responsive Design

**Priority:** Medium

**Timebox:** 30 minutes

**Mission:**
Explore the application interface across different
screen sizes and user interaction patterns.

**Areas to Explore:**

- Desktop navigation.
- Mobile navigation.
- Tablet layout.
- Button visibility.
- Text readability.
- Form alignment.
- Horizontal scrolling.
- Keyboard navigation.
- Error message clarity.
- Consistency of interface elements.

**Findings:** Pending

**Status:** Not Executed

---

### ET-008: Error Handling and Recovery

**Priority:** Medium

**Timebox:** 20 minutes

**Mission:**
Explore application behavior during unexpected
conditions and verify recovery mechanisms.

**Areas to Explore:**

- Temporary network disconnection.
- Slow network connection.
- Page refresh during form submission.
- Repeated button clicks.
- Invalid URL parameters.
- Navigation to nonexistent pages.
- Recovery after network restoration.

**Findings:** Pending

**Status:** Not Executed

## 6. Session Notes

| Session ID | Date | Duration | Observations | Bug IDs |
| --- | --- | --- | --- | --- |
| ET-001 | Pending | Pending | Pending | - |
| ET-002 | Pending | Pending | Pending | - |
| ET-003 | Pending | Pending | Pending | - |
| ET-004 | Pending | Pending | Pending | - |
| ET-005 | Pending | Pending | Pending | - |
| ET-006 | Pending | Pending | Pending | - |
| ET-007 | Pending | Pending | Pending | - |
| ET-008 | Pending | Pending | Pending | - |

## 7. Defect Reporting

All confirmed defects discovered during exploratory
testing will be documented in the bug-reports directory.

Each bug report should include:

- Bug ID.
- Title.
- Environment.
- Severity.
- Priority.
- Preconditions.
- Steps to reproduce.
- Expected result.
- Actual result.
- Supporting evidence.
- Status.

## 8. Execution Summary

| Metric | Count |
| --- | --- |
| Planned Sessions | 8 |
| Completed Sessions | 0 |
| Pending Sessions | 8 |
| Confirmed Defects | 0 |

## 9. Evidence

Screenshots and supporting evidence will be stored
in the screenshots directory.

Testing will use dedicated test accounts and
non-sensitive test data.

## 10. Conclusion

**Overall Status:** Not Executed

**Conclusion:** Pending exploratory testing execution.