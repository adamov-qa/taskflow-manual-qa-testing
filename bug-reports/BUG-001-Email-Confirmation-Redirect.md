# BUG-001 - Email Confirmation Redirects to Localhost

## Bug Details

- Bug ID: BUG-001
- Module: Authentication
- Severity: Medium
- Priority: High
- Status: Open
- Date: 2026-12-28
- Related Test: SMOKE-005

## Environment

- Application: TaskFlow
- Environment: Production (Netlify)
- Browser: Google Chrome (Incognito)
- URL: https://taskflow-student-app.netlify.app/

## Preconditions

- The application is accessible.
- A valid email address is available.
- The user is not registered.

## Steps to Reproduce

1. Open the TaskFlow application.
2. Navigate to the Registration page.
3. Enter a valid name, email and password.
4. Click the Register button.
5. Open the confirmation email.
6. Click the Confirm email address link.

## Expected Result

The email address is confirmed and the user is
redirected to the deployed TaskFlow application.

## Actual Result

The user is redirected to localhost.

The browser displays the following error:

ERR_CONNECTION_REFUSED

The user can still log in manually through the
deployed application after email confirmation.

## Reproducibility

Observed once.

## Suspected Root Cause

Incorrect authentication redirect URL
configuration in Supabase.

## Workaround

Manually open the deployed application and log in
using the registered credentials.

## Evidence
### Screenshot 1 - Email Confirmation

![Email Confirmation](../screenshots/BUG-001-Email-Confirmation.png)

### Screenshot 2 - Redirect Error

![Redirect Error](../screenshots/BUG-001-Redirect-Error.png)

## Additional Notes

Email confirmation and subsequent login work,
but the post-confirmation redirect is incorrect.