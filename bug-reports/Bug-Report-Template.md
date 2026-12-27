# TaskFlow - Bug Report Template

## 1. General Information

**Bug ID:** BUG-XXX

**Title:** [Short and descriptive bug title]

**Application:** TaskFlow Student Manager

**Module:** [Affected module]

**Reported By:** [Tester name]

**Date Reported:** YYYY-MM-DD

**Severity:** [Critical / High / Medium / Low]

**Priority:** [High / Medium / Low]

**Status:** New

**Reproducibility:** [Always / Sometimes / Once]

**Related Test Case:** [Test Case ID]

## 2. Test Environment

- Environment: [Local / Production]
- Application URL: [URL]
- Application Version: [Version or commit hash]
- Operating System: [OS and version]
- Browser: [Browser and version]
- Device: [Desktop / Mobile / Tablet]
- Screen Resolution: [Resolution]
- User Role: [Regular User / Admin / Guest]

## 3. Description

[Provide a clear description of the defect
and explain its impact on the application.]

## 4. Preconditions

- [Precondition 1]
- [Precondition 2]
- [Precondition 3]

## 5. Test Data

[Specify the non-sensitive test data used
to reproduce the defect.]

## 6. Steps to Reproduce

1. [First step]
2. [Second step]
3. [Third step]
4. [Observe the application behavior]

## 7. Expected Result

[Describe the expected application behavior.]

## 8. Actual Result

[Describe the actual application behavior.]

## 9. Impact

[Explain how the defect affects the user,
application functionality, or data integrity.]

## 10. Supporting Evidence

- Screenshot: [Relative file path]
- Video Recording: [If applicable]
- Console Errors: [If applicable]
- Network Errors: [If applicable]

## 11. Additional Notes

[Include any relevant observations,
workarounds, or additional information.]

## 12. Retest Information

**Retest Date:** Pending

**Retest Result:** Not Executed

**Regression Testing Required:** [Yes / No]

**Final Status:** Pending

---

## Severity Classification

| Severity | Description |
| --- | --- |
| Critical | Application unusable, major data loss, or critical security issue. |
| High | Major functionality fails without a reasonable workaround. |
| Medium | Functionality is affected but a workaround exists. |
| Low | Minor visual, usability, or cosmetic issue. |

## Priority Classification

| Priority | Description |
| --- | --- |
| High | Requires urgent resolution. |
| Medium | Should be resolved within a planned development cycle. |
| Low | Can be resolved in a future update. |

## Bug Lifecycle

New → Assigned → In Progress → Fixed → Retest → Closed

If the defect persists after retesting:

Retest → Reopened → In Progress

Other possible statuses:

- Deferred
- Rejected
- Duplicate
- Cannot Reproduce

## Bug Reporting Guidelines

- Use a unique ID for every defect.
- Report one defect per bug report.
- Write clear and reproducible steps.
- Separate expected and actual results.
- Assign appropriate severity and priority.
- Include supporting evidence when available.
- Link the related test case when applicable.
- Do not include passwords or sensitive information.
- Report only defects confirmed during testing.

## File Naming Convention

- BUG-001-Short-Description.md
- BUG-002-Short-Description.md
- BUG-003-Short-Description.md

Each confirmed defect should have a separate
Markdown file in the bug-reports directory.