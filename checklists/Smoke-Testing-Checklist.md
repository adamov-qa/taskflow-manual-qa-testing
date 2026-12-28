# TaskFlow - Smoke Testing Checklist

## 1. Objective

The purpose of smoke testing is to verify that the critical
functionalities of the TaskFlow application are working
before proceeding with detailed functional testing.

## 2. Test Environment

- Application: TaskFlow
- Application Type: Web Application
- Testing Type: Manual Smoke Testing
- Browser: Google Chrome
- Environment: Web
- Test Execution Date: 2026-12-28
- Tester: Aleks Adamov

## 3. Preconditions

- The application is accessible.
- A valid regular user account is available.
- A valid administrator account is available.
- An internet connection is available.
- Dedicated test data is prepared.

## 4. Application Availability

- [x] SMOKE-001: Verify that the application loads successfully.
- [x] SMOKE-002: Verify that the Home page is displayed.
- [x] SMOKE-003: Verify that the navigation menu is functional.

## 5. Authentication

- [x] SMOKE-004: Verify that the Registration page loads.
- [ ] SMOKE-005: Verify successful user registration.
- [ ] SMOKE-006: Verify successful login with valid credentials.
- [ ] SMOKE-007: Verify that invalid credentials are rejected.
- [ ] SMOKE-008: Verify successful logout.
- [ ] SMOKE-009: Verify that protected pages require authentication.

## 6. Dashboard

- [ ] SMOKE-010: Verify that the Dashboard loads successfully.
- [ ] SMOKE-011: Verify that the Projects counter is displayed.
- [ ] SMOKE-012: Verify that the Active Tasks counter is displayed.
- [ ] SMOKE-013: Verify that the Completed Tasks counter is displayed.
- [ ] SMOKE-014: Verify that statistics reflect the user's data.

## 7. Project Management

- [ ] SMOKE-015: Verify that the Projects page loads.
- [ ] SMOKE-016: Verify successful project creation.
- [ ] SMOKE-017: Verify that created projects are displayed.
- [ ] SMOKE-018: Verify that a project's task board opens.
- [ ] SMOKE-019: Verify successful project deletion.

## 8. Task Management

- [ ] SMOKE-020: Verify that the Tasks page loads.
- [ ] SMOKE-021: Verify successful task creation.
- [ ] SMOKE-022: Verify that created tasks are displayed.
- [ ] SMOKE-023: Verify that a task can be marked as completed.
- [ ] SMOKE-024: Verify successful task deletion.

## 9. File Attachments

- [ ] SMOKE-025: Verify successful file upload.
- [ ] SMOKE-026: Verify that uploaded attachments are displayed.
- [ ] SMOKE-027: Verify successful file download.

## 10. Administration and Access Control

- [ ] SMOKE-028: Verify administrator access to the Admin Panel.
- [ ] SMOKE-029: Verify that regular users cannot access the Admin Panel.
- [ ] SMOKE-030: Verify that users cannot access other users' private data.

## 11. User Interface

- [ ] SMOKE-031: Verify that the main pages are readable.
- [ ] SMOKE-032: Verify that the navigation links work.
- [ ] SMOKE-033: Verify that the application is usable on a mobile viewport.

## 12. Execution Summary

| Metric | Result |
| --- | --- |
| Total Checks | 33 |
| Passed | 0 |
| Failed | 0 |
| Blocked | 0 |
| Not Executed | 33 |

## 13. Exit Criteria

- All critical smoke checks have passed.
- No unresolved critical or blocking defects exist.
- The application is stable enough for further testing.

## 14. Overall Result

**Status:** Not Executed

**Conclusion:** Pending test execution.