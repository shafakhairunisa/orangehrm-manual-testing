# OrangeHRM — Manual Testing Plan

## 1. Introduction

This project focuses on manual testing of the OrangeHRM Open Source Demo, a web-based Human Resource Management System.

## 2. Test Objectives

- Validate core application functionalities.
- Verify positive and negative user scenarios.
- Identify and document reproducible defects.
- Evaluate input validation and error handling.
- Produce structured testing documentation.

## 3. Test Scope

### In Scope

| Module | Features |
|---|---|
| Authentication | Login, logout, input validation |
| PIM | Add, edit, and search employees |
| Admin | Add and search system users |
| Leave | Leave requests, search, and filters |

### Out of Scope

- Automation testing
- API testing
- Performance testing
- Security testing
- Mobile application testing
- Cross-browser testing

## 4. Test Strategy

Manual testing using a black-box testing approach.

| Type / Technique | Purpose |
|---|---|
| Functional Testing | Verify expected functionality |
| Positive Testing | Validate valid inputs |
| Negative Testing | Validate invalid inputs |
| Boundary Value Analysis | Evaluate input boundaries |
| Equivalence Partitioning | Group similar inputs |
| Exploratory Testing | Discover unexpected behaviour |
| Regression Testing | Verify existing functionality after changes, if applicable |

## 5. Test Environment

| Item | Details |
|---|---|
| Application | OrangeHRM Open Source Demo |
| URL | https://opensource-demo.orangehrmlive.com/ |
| Operating System | Windows 11 |
| Browser | Google Chrome |
| Device | Laptop |
| Tester | Shafa Khairunisa Salsabila |
| Tools | Google Sheets, GitHub Issues |
| Test Data | Fictional data |

## 6. Test Deliverables

- Test Plan
- Test Scenarios
- Test Cases
- Test Execution Report
- Bug Reports (if defects are found)
- Testing Evidence
- Test Summary Report

## 7. Entry and Exit Criteria

### Entry Criteria

- Application is accessible.
- Required modules are available.
- Testing environment is prepared.
- Test cases and test data are ready.

### Exit Criteria

- All planned test cases have been attempted.
- Testing results are documented.
- Identified defects are reported with evidence.
- Blocked and unexecuted cases are documented.
- Test Summary Report is completed.

## 8. Risks and Limitations

| Risk | Mitigation |
|---|---|
| Shared demo environment | Use unique fictional data |
| Unexpected data resets | Capture evidence immediately |
| Limited permissions | Document restricted functionality |
| Unavailable requirements | Document assumptions |
| Changes by other users | Verify test preconditions |
| Limited browser coverage | Document environment limitations |

## 9. Document Information

| Item | Details |
|---|---|
| Version | 1.0 |
| Author | Shafa Khairunisa Salsabila |
| Status | Draft |
| Project Type | Independent QA Portfolio Project |
