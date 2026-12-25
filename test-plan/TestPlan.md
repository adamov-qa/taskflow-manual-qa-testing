
# TaskFlow - Manual QA Test Plan

## 1. Project Overview

TaskFlow is a web-based task and project management application
that allows users to organize projects, manage tasks and upload
file attachments.

The application supports regular users and administrators.

**Application URL:** https://taskflow-student-app.netlify.app

**Test Plan Version:** 1.0

## 2. Test Objectives

- Verify that the application functions as expected.
- Identify and document software defects.
- Validate user authentication and authorization.
- Verify data integrity and user access restrictions.
- Evaluate usability and responsive design.

## 3. Test Scope

### In Scope

- User registration
- User login and logout
- Dashboard functionality
- Project management
- Task management
- File upload and download
- Admin panel
- Role-based access control
- Form validation
- Responsive design

### Out of Scope

- Performance and load testing
- Advanced penetration testing
- Automated testing

## 4. Test Environment

| Component | Details |
|---|---|
| Operating System | Windows |
| Primary Browser | Google Chrome |
| Secondary Browser | Microsoft Edge |
| Frontend | HTML, CSS, JavaScript, Bootstrap |
| Backend | Supabase |
| Hosting | Netlify |
| Version Control | Git and GitHub |
| Documentation | Markdown |

## 5. Testing Types

- Functional Testing
- Smoke Testing
- Regression Testing
- Exploratory Testing
- Positive Testing
- Negative Testing
- UI and Usability Testing
- Cross-Browser Testing
- Responsive Testing
- Authorization Testing

## 6. Test Approach

Testing will be performed manually using predefined test cases
and exploratory testing sessions.

Each test case will include preconditions, test steps,
expected results, actual results and execution status.

Identified defects will be documented with reproduction steps,
severity, priority and supporting evidence.

## 7. Entry Criteria

- The application is deployed and accessible.
- Test accounts are available.
- Core application functionality is implemented.
- The test environment is ready.

## 8. Exit Criteria

- All planned test cases have been executed.
- All identified defects have been documented.
- No unresolved critical or high-severity defects remain.
- A final test summary report has been prepared.

## 9. Risks

- Application downtime.
- Backend connectivity issues.
- Browser compatibility issues.
- Incorrect user permissions.
- Data integrity issues.
- Changes to application functionality during testing.

## 10. Test Deliverables

- Test Plan
- Test Cases
- Bug Reports
- Smoke Testing Checklist
- Regression Testing Checklist
- Exploratory Testing Notes
- Test Execution Report
- Screenshots and Supporting Evidence
