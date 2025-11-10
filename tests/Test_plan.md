**Project Overview**
Application: CleanCity — Waste Pickup Scheduler (QA Project)
Purpose: A web app simulating a waste management system for African cities. It is intentionally designed with functional and UI flaws for QA learners to practice manual and automated testing.

**Objectives**
Validate core functionality (pickup requests, feedback, filtering, admin updates).
Evaluate form validation and data persistence.
Identify accessibility and responsive design issues.
Execute both manual and automated tests to uncover intentional flaws.


**Scope**
In scope: Registration, Login, Pickup Request, Dashboard, Feedback, Awareness, Admin Panel.
Out of scope: Backend integrations, production data security (localStorage simulation only).


Test Types
Type
Tools / Focus

Manual functional testing
Browser-based verification of flows
Automated unit/integration
Jest + React Testing Library

Accessibility testing
Keyboard navigation, missing alt text, ARIA roles
Responsive UI
CSS grid layouts,
Boundary value analysis & Negative testing
Invalid/missing input values


**Entry & Exit Criteria**
Entry Criteria:
Environment set up (npm install/start).
Demo accounts accessible(from test-data)


**Exit Criteria:**
All high-severity defects resolved.
Core user flows verified manually.



**Environment Notes**
Frontend: React 18.2.0
Routing: React Router DOM 6.3.0
Data storage: localStorage (simulated backend)
Testing tools: Jest, React Testing Library


**
Risks / Assumptions**
Plain-text passwords stored in localStorage.
Intentional validation bugs may appear as defects.
Cross-browser differences not fully covered.


