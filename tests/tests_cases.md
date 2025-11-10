**Test Case Format:**
Test Case ID: Unique identifier (e.g., TC-FUNC-01 for Functional, TC-NFUNC-01 for Non-Functional).
Description: Brief overview.
Preconditions: Setup required.
Test Steps: Numbered actions.
Test Data: Sample inputs (from script.js samples or mock data in final_testing_plan.md).
Expected Result: Desired outcome.
Risk Category: From final_testing_plan.md (High/Medium).
Postconditions: Cleanup or state after test.
Total Test Cases: 45 (30 Functional, 15 Non-Functional), ensuring 100% coverage of features as per success criteria.

Introduction
This document provides detailed test cases for the CleanCity Waste Pickup Scheduler web application, based on the functional and non-functional requirements in final_testing_plan.md, project brief, and test-data.md. Test cases cover in-scope areas: Functional (User Authentication, Waste Management, Admin Functions, Content Features, Data Persistence, Form Validation) and Non-Functional (Performance, Usability, Accessibility, Security, Compatibility). Derived from architecture in index (2).html, script.js, styles.css, package.json (React 18.2.0, localStorage). Integrates all test data from test-data.md (user accounts, pickup requests JSON, blog/community posts, form validation data, edge cases, XSS/SQL payloads, boundaries, performance datasets). Out-of-scope: backend (no backend required). Intentional flaws (e.g., Eldoret filter bug, weak validations in script.js) targeted.

**
Functional Test Cases**
User Authentication (High Risk)
TC-FUNC-01
Description: Verify successful registration with valid data.
Preconditions: App loaded, no existing user with test email.
Test Steps: 1. Navigate to Register. 2. Enter name, email, password, confirm. 3. Submit.
Test Data: Name: "New Test User", Email: "newuser@test.com", Password: "NewPass123", Confirm: "NewPass123", Phone: "+1-555-9999".
Expected Result: User added to localStorage (script.js addUser), success message, redirect to login.
Risk Category: High.
Postconditions: User in storage.

TC-FUNC-02
Description: Verify registration fails with invalid data.
Preconditions: App loaded.
Test Steps: 1. Navigate to Register. 2. Enter invalid data. 3. Submit.
Test Data: Email: "invalid-email", Password: "short", Confirm: "mismatch", Name: "", Phone: "invalid-phone".
Expected Result: Errors (script.js handleRegisterSubmit), no user added.
Risk Category: High.
Postconditions: No change.

TC-FUNC-03
Description: Verify registration with boundary password (8+ chars).
Preconditions: App loaded.
Test Steps: 1. Navigate to Register. 2. Enter data. 3. Submit.
Test Data: Password: "ValidPass123" (valid), "short" (invalid).
Expected Result: Accepts valid, rejects invalid (but note script.js min 3, inconsistent with test-data.md 8+).
Risk Category: High.
Postconditions: User if valid.

TC-FUNC-04
Description: Verify login with regular user.
Preconditions: Users in localStorage (script.js initializeData + test-data.md).
Test Steps: 1. Navigate to Login. 2. Enter credentials. 3. Submit.
Test Data: Email: "user1@test.com", Password: "TestPass123".
Expected Result: Session set, nav shows dashboard/feedback (script.js updateNavigation).
Risk Category: High.
Postconditions: Logged in.

TC-FUNC-05
Description: Verify login fails with invalid credentials.
Preconditions: App loaded.
Test Steps: 1. Navigate to Login. 2. Enter wrong password. 3. Submit.
Test Data: Email: "user1@test.com", Password: "WrongPassword".
Expected Result: Error message, no session.
Risk Category: High.
Postconditions: Not logged in.

TC-FUNC-06
Description: Verify logout.
Preconditions: Logged in as "user2@test.com".
Test Steps: 1. Click Logout.
Test Data: N/A.
Expected Result: currentUser removed, nav reverts.
Risk Category: High.
Postconditions: Logged out.

TC-FUNC-07
Description: Verify admin login shows admin features.
Preconditions: Admin in storage.
Test Steps: 1. Login as admin.
Test Data: Email: "admin@cleancity.com", Password: "AdminPass123".
Expected Result: Admin link visible.
Risk Category: High.
Postconditions: Logged in as admin.

Waste Management (High Risk)
TC-FUNC-08
Description: Verify pickup request submission.
Preconditions: Home page.
Test Steps: 1. Fill form. 2. Submit.
Test Data: JSON: {"id":1,"userId":"user1@test.com","pickupDate":"2025-07-15","wasteType":"General","quantity":"Medium","status":"Pending","specialInstructions":"Please ring doorbell when arriving","address":"123 Main St, City, State 12345"}.
Expected Result: Added to storage (addPickupRequest), success.
Risk Category: High.
Postconditions: Request in storage.

TC-FUNC-09
Description: Verify invalid pickup data.
Preconditions: Home.
Test Steps: 1. Submit invalid.
Test Data: Date: Yesterday's date, Waste Type: (empty), Quantity: (empty), Instructions: (very long text > 200 chars).
Expected Result: Errors (validatePickupForm).
Risk Category: High.
Postconditions: No submission.

TC-FUNC-10
Description: Verify boundary name (2-50 chars).
Preconditions: Home.
Test Steps: 1. Enter name. 2. Submit.
Test Data: Name: "Very Long Name That Exceeds The Maximum Character Limit And Should Be Rejected By The System" (>50).
Expected Result: Error if >50 (but script.js min 2, no max).
Risk Category: High.
Postconditions: No if invalid.

TC-FUNC-11
Description: Verify date boundaries.
Preconditions: Home.
Test Steps: 1. Enter date. 2. Submit.
Test Data: Minimum: Tomorrow, Maximum: 30 days, Invalid: 31 days.
Expected Result: Accepts valid, rejects invalid (but script.js optional, no bounds).
Risk Category: High.
Postconditions: Request if valid.

TC-FUNC-12
Description: View history.
Preconditions: Logged in, requests in storage.
Test Steps: 1. Navigate to Dashboard.
Test Data: Sample requests from test-data.md.
Expected Result: Table shows.
Risk Category: High.
Postconditions: No change.

TC-FUNC-13
Description: Filter by status.
Preconditions: Dashboard.
Test Steps: 1. Select "Pending".
Test Data: Pending JSON.
Expected Result: Only Pending.
Risk Category: High.
Postconditions: Filtered.

TC-FUNC-14
Description: Filter by location (Eldoret bug).
Preconditions: Dashboard.
Test Steps: 1. Select "Eldoret".
Test Data: Requests with locations.
Expected Result: Eldoret (actual: Nairobi bug).
Risk Category: High.
Postconditions: Filtered.

TC-FUNC-15
Description: Update status as cancel proxy.
Preconditions: Admin logged in.
Test Steps: 1. Update to "Missed".
Test Data: ID: 3, Status: "Completed" JSON.
Expected Result: Updated.
Risk Category: High.
Postconditions: Changed.
**
**Admin Functions (High Risk)****
TC-FUNC-16
Description: Update request status.
Preconditions: Admin.
Test Steps: 1. Select ID, status. 2. Update.
Test Data: ID: 2, Status: "Confirmed" to "Completed".
Expected Result: Updated.
Risk Category: High.
Postconditions: Updated.

TC-FUNC-17
Description: View statistics.
Preconditions: Admin.
Test Steps: 1. Load.
Test Data: Multiple requests.
Expected Result: Counts match.
Risk Category: High.
Postconditions: No change.

TC-FUNC-18
Description: User management (update).
Preconditions: Admin.
Test Steps: 1. Update user.
Test Data: User: "moderator@cleancity.com".
Expected Result: Updated (no auth bug).
Risk Category: High.
Postconditions: Updated.

**Content Features (Medium Risk)**
TC-FUNC-19
Description: View blog posts.
Preconditions: Awareness (static, proxy for blog).
Test Steps: 1. Navigate.
Test Data: JSON: {"id":1,"title":"5 Ways to Reduce Household Waste","content":"Simple tips..."}.
Expected Result: Displays.
Risk Category: Medium.
Postconditions: No change.

TC-FUNC-20
Description: View draft posts (static proxy).
Preconditions: Awareness.
Test Steps: 1. View sections.
Test Data: JSON: {"id":4,"title":"Understanding Recycling Symbols","content":"A quick guide..."}.
Expected Result: Displays.
Risk Category: Medium.
Postconditions: No change.

TC-FUNC-21
Description: Submit feedback (community proxy).
Preconditions: Feedback.
Test Steps: 1. Fill. 2. Submit.
Test Data: JSON: {"id":1,"content":"Just scheduled...","author":"Sarah J."}.
Expected Result: Added.
Risk Category: Medium.
Postconditions: Stored.

TC-FUNC-22
Description: Feedback validation.
Preconditions: Feedback.
Test Steps: 1. Submit empty comments.
Test Data: Empty instructions.
Expected Result: Accepts (flaw).
Risk Category: Medium.
Postconditions: Submitted.

**Data Persistence (High Risk)**
TC-FUNC-23
Description: Data after refresh.
Preconditions: Data added.
Test Steps: 1. Add request. 2. Refresh.
Test Data: Pending JSON.
Expected Result: Persists.
Risk Category: High.
Postconditions: Intact.

TC-FUNC-24
Description: Corrupted data handling.
Preconditions: Invalid JSON in storage.
Test Steps: 1. Load app.
Test Data: Corrupted storage.
Expected Result: Handles error (script.js try-catch).
Risk Category: High.
Postconditions: Defaults.

TC-FUNC-25
Description: User persistence.
Preconditions: Registered.
Test Steps: 1. Register. 2. Reload.
Test Data: "user3@test.com".
Expected Result: Persists.
Risk Category: High.
Postconditions: Available.

**Form Validation (High Risk)**
TC-FUNC-26
Description: Login validation.
Preconditions: Login.
Test Steps: 1. Submit empty.
Test Data: Empty.
Expected Result: Errors.
Risk Category: High.
Postconditions: No login.

TC-FUNC-27
Description: Email format.
Preconditions: Register.
Test Steps: 1. Enter invalid.
Test Data: "test+tag@domain.com" (valid), "invalid-email" (invalid).
Expected Result: Accepts valid.
Risk Category: High.
Postconditions: No if invalid.

TC-FUNC-28
Description: Duplicate email.
Preconditions: Existing user.
Test Steps: 1. Register duplicate.
Test Data: "user1@test.com".
Expected Result: Fails.
Risk Category: High.
Postconditions: No duplicate.

TC-FUNC-29
Description: Waste type radio.
Preconditions: Home.
Test Steps: 1. Submit without.
Test Data: Empty.
Expected Result: Error.
Risk Category: High.
Postconditions: No.

TC-FUNC-30
Description: Location select.
Preconditions: Home.
Test Steps: 1. Submit default.
Test Data: Value: "".
Expected Result: Error.
Risk Category: High.
Postconditions: No.

**Non-Functional Test Cases**
**Performance (High Risk)**
TC-NFUNC-01
Description: Page load.
Preconditions: Clean.
Test Steps: 1. Load home.
Test Data: N/A.
Expected Result: <2s.
Risk Category: High.
Postconditions: N/A.

TC-NFUNC-02
Description: Large dataset.
Preconditions: 5000+ requests.
Test Steps: 1. Load dashboard.
Test Data: 5000+ requests, 1000+ users.
Expected Result: No lag.
Risk Category: High.
Postconditions: N/A.

TC-NFUNC-03
Description: Network conditions.
Preconditions: Throttle.
Test Steps: 1. Load on Slow 3G.
Test Data: Slow 3G: 780 Kbps.
Expected Result: Loads.
Risk Category: High.
Postconditions: N/A.

**Usability (Medium Risk)**
TC-NFUNC-04
Description: Navigation.
Preconditions: Loaded.
Test Steps: 1. Use links.
Test Data: N/A.
Expected Result: Switches.
Risk Category: Medium.
Postconditions: N/A.

TC-NFUNC-05
Description: Form usability.
Preconditions: Home.
Test Steps: 1. Fill.
Test Data: Valid data.
Expected Result: Clear.
Risk Category: Medium.
Postconditions: N/A.

TC-NFUNC-06
Description: Mobile menu.
Preconditions: Mobile.
Test Steps: 1. Click hamburger.
Test Data: Orientation: Portrait.
Expected Result: Toggles.
Risk Category: Medium.
Postconditions: N/A.

**Accessibility (Medium Risk)**
TC-NFUNC-07
Description: Alt text.
Preconditions: Awareness.
Test Steps: 1. Inspect.
Test Data: Test images with/without alt.
Expected Result: Present.
Risk Category: Medium.
Postconditions: N/A.

TC-NFUNC-08
Description: Keyboard nav.
Preconditions: Form.
Test Steps: 1. Tab.
Test Data: ARIA labels test.
Expected Result: Focusable.
Risk Category: Medium.
Postconditions: N/A.

TC-NFUNC-09
Description: Screen reader.
Preconditions: Awareness.
Test Steps: 1. Read headings.
Test Data: Screen reader content.
Expected Result: Readable.
Risk Category: Medium.
Postconditions: N/A.

**Security (High Risk)**
TC-NFUNC-10
Description: XSS sanitization.
Preconditions: Forms.
Test Steps: 1. Enter payload.
Test Data: "<script>alert('XSS')</script>".
Expected Result: Sanitized.
Risk Category: High.
Postconditions: No alert.

TC-NFUNC-11
Description: Password storage.
Preconditions: Registered.
Test Steps: 1. Inspect storage.
Test Data: N/A.
Expected Result: Hashed.
Risk Category: High.
Postconditions: N/A.

TC-NFUNC-12
Description: SQL injection.
Preconditions: Forms (localStorage proxy).
Test Steps: 1. Enter payload.
Test Data: "' OR '1'='1".
Expected Result: No effect.
Risk Category: High.
Postconditions: N/A.

**Compatibility (Medium Risk)**
TC-NFUNC-13
Description: Cross-browser.
Preconditions: Load in Chrome/Firefox.
Test Steps: 1. Test forms.
Test Data: Browser-specific features.
Expected Result: Consistent.
Risk Category: Medium.
Postconditions: N/A.

TC-NFUNC-14
Description: Mobile responsive.
Preconditions: iPhone SE.
Test Steps: 1. View.
Test Data: Device sizes, touch targets 44x44px.
Expected Result: Adjusts.
Risk Category: Medium.
Postconditions: N/A.

TC-NFUNC-15
Description: Tablet.
Preconditions: iPad.
Test Steps: 1. Check orientation.
Test Data: Landscape mode.
Expected Result: Proper.
Risk Category: Medium.
Postconditions: N/A.
