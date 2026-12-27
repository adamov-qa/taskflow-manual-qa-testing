# TaskFlow - Regression Testing Checklist

## 1. Objective

The purpose of regression testing is to verify that existing
application functionalities continue to work correctly after
bug fixes, updates, or new feature implementations.

## 2. Test Environment

- Application: TaskFlow
- Application Type: Web Application
- Testing Type: Manual Regression Testing
- Browser: Google Chrome
- Environment: Web
- Application Version: Pending
- Test Execution Date: Pending
- Tester: Aleks Adamov

## 3. Preconditions

- The application is accessible.
- Smoke testing has been completed successfully.
- Regular user and administrator accounts are available.
- Dedicated test data is prepared.
- Recent application changes have been reviewed.

## 4. Authentication

- [ ] REG-001: Verify successful user registration.
- [ ] REG-002: Verify registration with an existing email.
- [ ] REG-003: Verify registration with invalid input.
- [ ] REG-004: Verify login with valid credentials.
- [ ] REG-005: Verify login with invalid credentials.
- [ ] REG-006: Verify login with empty required fields.
- [ ] REG-007: Verify session persistence after page refresh.
- [ ] REG-008: Verify successful logout.
- [ ] REG-009: Verify protected page access after logout.
- [ ] REG-010: Verify unauthorized access restrictions.

## 5. Project Management

- [ ] REG-011: Verify successful project creation.
- [ ] REG-012: Verify project creation without a name.
- [ ] REG-013: Verify project creation with an empty description.
- [ ] REG-014: Verify that project data persists after page refresh.
- [ ] REG-015: Verify that multiple projects are displayed correctly.
- [ ] REG-016: Verify navigation to a project's task board.
- [ ] REG-017: Verify successful project deletion.
- [ ] REG-018: Verify cancellation of project deletion.
- [ ] REG-019: Verify isolation of projects between users.
- [ ] REG-020: Verify the empty projects list.

## 6. Task Management

- [ ] REG-021: Verify successful task creation.
- [ ] REG-022: Verify task creation without a title.
- [ ] REG-023: Verify task creation with an empty description.
- [ ] REG-024: Verify the default status of a newly created task.
- [ ] REG-025: Verify that a task can be marked as completed.
- [ ] REG-026: Verify that task status persists after page refresh.
- [ ] REG-027: Verify successful task deletion.
- [ ] REG-028: Verify cancellation of task deletion.
- [ ] REG-029: Verify task filtering by project.
- [ ] REG-030: Verify isolation of tasks between users.

## 7. Dashboard

- [ ] REG-031: Verify successful Dashboard loading.
- [ ] REG-032: Verify the accuracy of the Projects counter.
- [ ] REG-033: Verify the accuracy of the Active Tasks counter.
- [ ] REG-034: Verify the accuracy of the Completed Tasks counter.
- [ ] REG-035: Verify statistics after project creation.
- [ ] REG-036: Verify statistics after project deletion.
- [ ] REG-037: Verify statistics after task creation.
- [ ] REG-038: Verify statistics after task completion.
- [ ] REG-039: Verify statistics after task deletion.
- [ ] REG-040: Verify statistics for a user with no data.

## 8. File Attachments

- [ ] REG-041: Verify successful file upload.
- [ ] REG-042: Verify that uploaded attachments are displayed.
- [ ] REG-043: Verify successful file download.
- [ ] REG-044: Verify attachment persistence after page refresh.
- [ ] REG-045: Verify that unauthorized users cannot access private attachments.

## 9. Administration and Security

- [ ] REG-046: Verify administrator access to the Admin Panel.
- [ ] REG-047: Verify that regular users cannot access the Admin Panel.
- [ ] REG-048: Verify that unauthenticated users cannot access protected data.
- [ ] REG-049: Verify that users cannot modify other users' data.
- [ ] REG-050: Verify that user permissions remain unchanged after logout and login.

## 10. User Interface and Compatibility

- [ ] REG-051: Verify that all navigation links work correctly.
- [ ] REG-052: Verify that forms and buttons are displayed correctly.
- [ ] REG-053: Verify responsive layout on a mobile viewport.
- [ ] REG-054: Verify responsive layout on a tablet viewport.
- [ ] REG-055: Verify responsive layout on a desktop viewport.
- [ ] REG-056: Verify core functionality in Google Chrome.
- [ ] REG-057: Verify core functionality in Mozilla Firefox.
- [ ] REG-058: Verify core functionality in Microsoft Edge.
- [ ] REG-059: Verify that validation messages are readable.
- [ ] REG-060: Verify that no unexpected JavaScript errors occur during core workflows.

## 11. Execution Guidelines

- Execute the checklist after application changes.
- Prioritize affected features and critical business workflows.
- Record the actual result of each executed check.
- Mark successful checks as Passed.
- Mark unsuccessful checks as Failed.
- Mark checks that cannot be executed as Blocked.
- Create bug reports for confirmed defects.
- Capture screenshots when necessary.
- Retest fixed defects before closing them.

## 12. Execution Summary

| Metric | Result |
| --- | --- |
| Total Checks | 60 |
| Passed | 0 |
| Failed | 0 |
| Blocked | 0 |
| Not Executed | 60 |

## 13. Exit Criteria

- All critical regression checks have passed.
- No unresolved critical or blocking defects exist.
- Existing functionalities remain operational.
- All failed checks are documented.
- Remaining risks are documented and reviewed.

## 14. Overall Result

**Status:** Not Executed

**Conclusion:** Pending regression test execution.