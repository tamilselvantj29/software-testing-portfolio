
# Test Execution Report

## 1. Project Information

| Field | Details |
|---|---|
| Project Name | Software Testing Portfolio |
| Module | Web Application Testing |
| Testing Type | Manual Testing |
| Test Environment | Chrome Browser |
| Operating System | Windows 11 |
| Test Execution Status | Completed |
| Prepared By | Tamilselvan T |

## 2. Test Execution Summary

This document provides the summary of test execution activities performed during the software testing process.

The test cases were executed based on the prepared test scenarios and test cases. Actual results were compared against expected results to identify defects.

## 3. Test Execution Results

| Test Status | Count |
|---|---:|
| Total Test Cases | 20 |
| Passed | 15 |
| Failed | 3 |
| Blocked | 1 |
| Not Executed | 1 |

## 4. Test Execution Details

| Test Case ID | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| TC_001 | Verify application launch | Application should launch successfully | Application launched successfully | Pass |
| TC_002 | Verify login with valid credentials | User should log in successfully | User logged in successfully | Pass |
| TC_003 | Verify login with invalid credentials | Error message should appear | Error message displayed | Pass |
| TC_004 | Verify mandatory field validation | Validation message should appear | Validation message displayed | Pass |
| TC_005 | Verify forgot password functionality | Password reset option should work | Password reset worked | Pass |
| TC_006 | Verify logout functionality | User should log out successfully | User logged out successfully | Pass |
| TC_007 | Verify search functionality | Relevant results should display | Relevant results displayed | Pass |
| TC_008 | Verify empty search | Validation should appear | No validation displayed | Fail |
| TC_009 | Verify page navigation | Correct page should open | Correct page opened | Pass |
| TC_010 | Verify session timeout | Session should expire | Session did not expire | Fail |
| TC_011 | Verify browser compatibility | Application should work in supported browsers | Application worked as expected | Pass |
| TC_012 | Verify responsive layout | Layout should adjust to screen size | Layout adjusted correctly | Pass |
| TC_013 | Verify duplicate submission | Duplicate submission should be prevented | Duplicate submission occurred | Fail |
| TC_014 | Verify form submission | Form should submit successfully | Form submitted successfully | Pass |
| TC_015 | Verify email validation | Invalid email should be rejected | Invalid email rejected | Pass |
| TC_016 | Verify password masking | Password should be masked | Password was masked | Pass |
| TC_017 | Verify mandatory email field | Validation should appear | Validation displayed | Pass |
| TC_018 | Verify application performance | Page should load within acceptable time | Page loaded successfully | Pass |
| TC_019 | Verify payment functionality | Payment should complete successfully | Testing blocked due to unavailable payment environment | Blocked |
| TC_020 | Verify notification functionality | Notification should be displayed | Not executed | Not Executed |

## 5. Defect Summary

| Defect ID | Related Test Case | Defect Description | Severity | Status |
|---|---|---|---|---|
| BUG_001 | TC_008 | Empty search does not display validation message | Medium | Open |
| BUG_002 | TC_010 | Session timeout is not working | High | Open |
| BUG_003 | TC_013 | Duplicate form submission is allowed | High | Open |

## 6. Test Execution Metrics

- Total Test Cases: 20
- Passed Test Cases: 15
- Failed Test Cases: 3
- Blocked Test Cases: 1
- Not Executed Test Cases: 1

### Pass Percentage

Pass Percentage = (Passed Test Cases / Total Executed Test Cases) × 100

Pass Percentage = (15 / 19) × 100 = 78.95%

## 7. Observations

- Most of the executed test cases passed successfully.
- Three defects were identified during execution.
- One test case was blocked due to an unavailable payment environment.
- One test case was not executed.
- Defects were documented for further investigation.

## 8. Conclusion

The test execution was completed based on the prepared test cases.

Out of 19 executed test cases, 15 passed and 3 failed, while 1 was blocked. One additional test case remains not executed.

The identified defects should be fixed and verified through retesting before considering the application ready for release.

## 9. Prepared By

**Name:** Tamilselvan T

**Role:** Software Tester / QA Engineer

**Document:** Test Execution Report
