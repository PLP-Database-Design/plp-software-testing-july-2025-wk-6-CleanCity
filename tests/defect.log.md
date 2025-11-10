Introduction
This defect log documents defects identified during testing, based on test cases using final_testing_plan.md, test-data.md, index (2).html, script.js, styles.css, package.json. Total: 18 defects (3 Critical, 5 Major, 5 Medium, 5 Minor). Categorized by severity/priority. Each entry: Defect ID, Summary, Description, Environment, Severity, Priority, Steps to Reproduce, Expected vs Actual, Attachments (code refs), Status (Open).

Defect List
DEFECT-001
Summary: Plain-text passwords in localStorage.
Description: Passwords stored without hashing (script.js addUser).
Environment: Any browser, localStorage.
Severity: Critical.
Priority: High.
Steps to Reproduce: 1. Register with test-data.md "newuser@test.com". 2. Inspect storage.
Expected: Hashed. Actual: Plain.
Source: script.js lines 273-287.
Status: Open.

DEFECT-002
Summary: No auth checks for updateUser/deleteUser.
Description: Vulnerable to IDOR (script.js).
Environment: Browser.
Severity: Critical.
Priority: High.
Steps: 1. Call updateUser with foreign ID from test-data.md users.
Expected: Denied. Actual: Updates.
Source: script.js lines 317-332.
Status: Open.


DEFECT-003
Summary: Enumeration vulnerability in getUserByEmail.
Description: Allows brute-force (script.js).
Environment: Browser.
Severity: Critical.
Priority: High.
Steps: 1. Loop getUserByEmail with emails.
Expected: Limited. Actual: Unlimited.
Source: script.js line 303.
Status: Open.

DEFECT-004
Summary: Eldoret filter returns Nairobi data.
Description: Bug in filterRequestsByLocation (script.js).
Environment: Dashboard.
Severity: Major.
Priority: High.
Steps: 1. Filter "Eldoret" with test-data.md requests.
Expected: Eldoret. Actual: Nairobi.
Source: script.js lines 214-222.
Status: Open.

DEFECT-005
Summary: Weak password validation.
Description: Min 3 chars (script.js), conflicts test-data.md 8+.
Environment: Register.
Severity: Major.
Priority: Medium.
Steps: 1. Register "abc".
Expected: Reject. Actual: Accepts.
Attachments: HTML id="register-password" small text.
Status: Open.

DEFECT-006
Summary: No required validation for preferredDate.
Description: Optional but needed (script.js validatePickupForm).
Environment: Home form.
Severity: Major.
Priority: High.
Steps: 1. Submit without date using test-data.md invalid.
Expected: Error. Actual: Accepts.
Source: script.js line 734.
Status: Open.

DEFECT-007
Summary: No comments validation in feedback.
Description: Should require (script.js validateFeedbackForm).
Environment: Feedback.
Severity: Major.
Priority: Medium.
Steps: 1. Submit empty comments.
Expected: Error. Actual: Accepts.
Attachments: script.js lines 798-809.
Status: Open.

DEFECT-008
Summary: Inconsistent name validation.
Description: Checks <2 but test-data.md 2-50 (script.js).
Environment: Home.
Severity: Major.
Priority: High.
Steps: 1. Enter "a".
Expected: Error. Actual: Error, but max not enforced.
Attachments: script.js line 725.
Status: Open.

DEFECT-009
Summary: Missing alt text on images.
Description: Awareness imgs lack alt (HTML).
Environment: Awareness page.
Severity: Medium.
Priority: Medium.
Steps: 1. Inspect imgs.
Expected: Alt. Actual: Missing.
Attachments: HTML lines 295-313.
Status: Open.

DEFECT-010
Summary: Keyboard navigation skips.
Description: Labels not associated (HTML).
Environment: Forms.
Severity: Medium.
Priority: Low.
Steps: 1. Tab through.
Expected: Focus. Actual: Skips.
Attachments: HTML for= ids.
Status: Open.

DEFECT-011
Summary: No logout confirmation.
Description: Immediate (script.js).
Environment: Nav.
Severity: Medium.
Priority: Medium.
Steps: 1. Click logout.
Expected: Prompt. Actual: Direct.
Source: script.js line 268.
Status: Open.

DEFECT-012
Summary: Inefficient DOM updates.
Description: innerHTML in displayRequests (script.js).
Environment: Dashboard with 2000+ posts.
Severity: Medium.
Priority: Low.
Steps: 1. Load many.
Expected: Smooth. Actual: Lag.
Attachments: script.js line 854.
Status: Open.

DEFECT-013
Summary: Mobile table overflow clipped.
Description: CSS media @480px.
Environment: Mobile.
Severity: Medium.
Priority: Medium.
Steps: 1. Resize.
Expected: Scroll. Actual: Clipped.
Attachments: styles.css line 437.
Status: Open.

DEFECT-014
Summary: Truncated filter-count text.
Description: Style issue (HTML/CSS).
Environment: Dashboard.
Severity: Minor.
Priority: Low.
Steps: 1. Apply filters.
Expected: Full. Actual: Truncated.
Attachments: HTML id="filter-count".
Status: Open.

DEFECT-015
Summary: Inconsistent button sizes.
Description: Disabled style variance (CSS).
Environment: Admin.
Severity: Minor.
Priority: Low.
Steps: 1. Disable updateBtn.
Expected: Consistent. Actual: Variance.
Attachments: styles.css btn.
Status: Open.

DEFECT-016
Summary: No loading indicators.
Description: loadDashboardData lacks (script.js).
Environment: Dashboard.
Severity: Minor.
Priority: Low.
Steps: 1. Load.
Expected: Loader. Actual: Blank.
Attachments: script.js line 823.
Status: Open.

DEFECT-017
Summary: Hamburger menu not auto-closing.
Description: No close on click (script.js).
Environment: Mobile.
Severity: Minor.
Priority: Low.
Steps: 1. Click link.
Expected: Close. Actual: Open.
Attachments: script.js hamburger.
Status: Open.

DEFECT-018
Summary: Awareness grid minor overlap on mobile.
Description: Gap inconsistent (CSS).
Environment: Mobile.
Severity: Minor.
Priority: Low.
Steps: 1. View mobile.
Expected: Clean. Actual: Overlap.
Attachments: styles.css line 596.
Status: Open.

Summary
Defects: 18. Distribution: Critical 3, Major 5, Medium 5, Minor 5. All open. Linked to test-data.md scenarios
