# Impact Analysis Report

**Repository:** https://github.com/tboody/Library-Website  
**Generated:** April 16, 2026 at 03:55 PM  
**Risk Level:** MEDIUM (Score: 35/100)

---

## Overview

| Metric | Value |
|---|---|
| Risk Score | 35/100 |
| Direct Callers | 0 |
| Total Callers | 0 |
| Graph Depth | 0 |
| Affected Packages | 0 |
| Has Tests | ❌ No |


---

## What is Changing

The `login.php` file is the primary authentication entry point for the library application. It validates user credentials against the database, establishes session state by setting `$_SESSION['username']`, and redirects authenticated users to `login_homepage.php`. Modifying or removing this file would eliminate the primary mechanism for users to authenticate and establish session-based access to protected features like book reservations and viewing reserved books.

## Direct Impact

Three navigation entry points link directly to `login.php`: - `index.html:13`: Primary site entry point uses hardcoded localhost URL `http://localhost/webdev/lib/login.php` - `registration.php:46`: Post-registration navigation link redirects users to login page - `login_homepage.php:23`: Re-login option from the authenticated homepage - `login.php:17`: Self-posting form action Removal would create three broken navigation links requiring updates to alternative authentication or placeholder pages. The self-posting form behavior in `login.php:17` would need to be redirected to a replacement authentication endpoint.

## Indirect Impact

Four PHP files consume the `$_SESSION['username']` value established by `login.php:53`: **Depth-2 transitive dependencies (session consumers):** - `reservation.php:37`: Directly reads `$_SESSION['username']` into `$accountholder` without null checking; would produce undefined index warning and break all book reservation queries that filter by username - `viewreg.php:4`: Directly reads `$_SESSION['username']` into `$accountholder` without null checking; would break the display of user-specific reserved books (query on line 43) - `logout.php:5`: Attempts to unset `$_SESSION['username']`; would still function but would have no session to destroy - `login_homepage.php:4`: Safely checks session with `isset()` before assignment; would gracefully degrade but show no user greeting **Critical transitive chain:** `login.php` → establishes session → `reservation.php` → writes to `reservations` table → `viewreg.php` displays reservations Without `login.php`, users cannot access any authenticated features. The entire reservation workflow becomes unreachable. The application would revert to a registration-only system with no ability to use the core book reservation functionality.

## Critical Paths

1. **Primary authentication flow:** `index.html:13` → `login.php` → sets `$_SESSION['username']` → `login_homepage.php` → displays authenticated UI **Risk**: Eliminates the only entry point to authenticated features; entire application becomes unusable for core functionality. 2. **Book reservation authentication chain:** `login.php:53` (sets session) → `reservation.php:37` (reads session) → `reservation.php:69` (INSERT INTO reservations with username) → database persistence **Risk**: Without session establishment, reservation writes use undefined username, causing data corruption or query failure. Critical data integrity issue. 3. **User reservation viewing chain:** `login.php:53` (sets session) → `viewreg.php:4` (reads session) → `viewreg.php:43` (SELECT WHERE username) → displays user's books **Risk**: Queries would fail or return incorrect data; users cannot view their reservations, breaking the read path of the reservation feature. 4. **Post-registration login flow:** `registration.php` (user registers) → `registration.php:46` (link to login.php) → `login.php` (authenticate new user) → authenticated session **Risk**: New users complete registration but cannot authenticate, creating a dead-end user journey. No feedback that registration succeeded because they cannot log in. 5. **Re-authentication flow:** User logged out → `logout.php` → `logout.php:18` (redirects to index.html) → `index.html:13` → `login.php` → re-establish session **Risk**: Logout flow works, but users cannot log back in. One-way exit from the application.

## Safety Net

**Existing protections:** - None identified. No unit tests, integration tests, or automated test coverage found for `login.php`. - No session timeout, CSRF protection, rate limiting, or brute force prevention. - No logging or monitoring of authentication attempts. - No feature flags or gradual rollout mechanisms. - No health checks that verify authentication is functional. **Gaps:** - **Zero test coverage**: Changes to authentication logic cannot be regression tested. - **No authentication middleware**: Session checking is scattered across individual files rather than centralized. - **No monitoring**: Failed login attempts, session hijacking, or authentication bypasses would go undetected. - **No rollback mechanism**: If authentication is broken in production, there's no quick rollback beyond reverting code. - **No staged deployment**: Direct production changes with no canary or blue-green deployment. - **Hardcoded localhost URLs**: `index.html:13` uses `http://localhost/webdev/lib/login.php`, suggesting this is not production-ready infrastructure.

## Risk Assessment

The pre-computed risk score of 35/100 (MEDIUM) significantly underestimates the actual blast radius. While static analysis shows zero function call sites (because this is a web entry point accessed via HTTP, not PHP function calls), the runtime impact is severe. **Risk upgrade justification:** - `login.php` is the single point of authentication with no alternatives - Session state (`$_SESSION['username']`) is consumed by 100% of authenticated features - Two critical consumers (`reservation.php`, `viewreg.php`) lack null safety, causing immediate breakage - The entire reservation workflow (core business functionality) depends on this authentication - No test coverage means regressions are silent until runtime - No monitoring or rollback capability for authentication failures - Navigation from three entry points breaks immediately with visible 404 errors - Data integrity risk: database operations use session username directly in queries The impact spans all authenticated pages, core business logic (reservations), and the complete user journey from registration through feature usage. This is not a localized change—it's a foundational dependency. RISK: CRITICAL

## Testing Strategy

**Before merge:** - **Missing tests to add:** - Unit test for authentication logic: valid credentials, invalid credentials, SQL injection attempts, empty inputs - Integration test for session creation and consumption across `login.php` → `reservation.php` workflow - Integration test for login → logout → re-login cycle - Test for undefined session handling in `reservation.php` and `viewreg.php` when session is not set - Test for navigation link integrity from `index.html`, `registration.php`, `login_homepage.php` - **Manual validation paths:** - Navigate from `index.html` → click login link → verify no 404 - Complete registration → click login link from `registration.php:46` → verify authentication - Login with valid credentials → verify redirect to `login_homepage.php` → verify username displays - Login → navigate to `reservation.php` → verify no PHP warnings about undefined `$_SESSION['username']` - Login → navigate to `viewreg.php` → verify reserved books query executes - Login → logout → verify session destroyed → attempt to access `reservation.php` → verify appropriate handling **Before deploy:** - Smoke test: End-to-end user flow registration → login → reserve book → view reservations → logout - Verify database connection in `db.php` is configured for production environment - Check PHP error reporting settings (currently set to display all errors via `ini_set` in `db.php:5-6`) - Verify session configuration (timeout, cookie settings, secure flag for HTTPS) **Post-deploy smoke checks:** - Monitor for 404 errors on `/login.php` endpoint - Monitor for PHP undefined index warnings related to `$_SESSION['username']` - Verify authentication success rate (requires adding logging first) - Check database for malformed reservation entries with empty usernames - Verify user complaints about inability to login or access reservations

## Next Steps

**If modifying `login.php`:** 1. **Update all navigation references** if URL or filename changes: - `index.html:13`: Update hardcoded localhost URL - `registration.php:46`: Update href - `login_homepage.php:23`: Update href - `login.php:17`: Update form action 2. **Update session contract** if session variable name changes from `$_SESSION['username']`: - `reservation.php:37`: Update session key read - `viewreg.php:4`: Update session key read - `logout.php:5`: Update session key unset - `login_homepage.php:4`: Update session key check 3. **Add defensive coding to session consumers:** - `reservation.php:36-37`: Add `session_start()` and null check before reading session - `viewreg.php:3-4`: Add null check and redirect to login if not authenticated 4. **Add authentication tests** (currently zero coverage): - Create `tests/login_test.php` for credential validation - Create `tests/session_integration_test.php` for end-to-end flow 5. **Security improvements** (if modifying authentication logic): - Replace plaintext password storage with `password_hash()`/`password_verify()` - Add CSRF tokens to login form - Add rate limiting to prevent brute force - Use prepared statements instead of `mysqli_real_escape_string()` for SQL injection prevention **If removing `login.php`:** 1. **Provide alternative authentication mechanism** before removal 2. **Update all four session consumers** to use new auth pattern 3. **Update three navigation entry points** to new auth endpoint 4. **Add session management middleware** to centralize authentication checks 5. **Migrate existing user sessions** or force re-authentication 6. **Add monitoring** for authentication failures during transition

---

*Report generated by [CodeFlowAI](https://codeflowai.dev)*