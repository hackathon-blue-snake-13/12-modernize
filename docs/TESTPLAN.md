# Test Plan - COBOL Student Account Management System

**Document Version:** 1.0  
**Date Created:** 2026-12-08  
**Last Updated:** 2026-12-08  
**Status:** Current  

## Document Overview

This test plan provides comprehensive test coverage for the COBOL-based student account management system. It includes test cases for all business logic, user interactions, and edge cases. This plan is intended for:
- Business stakeholder validation
- Requirement verification
- Unit test development for Node.js migration
- Integration test development for Node.js migration
- Regression testing

## Test Scope

### In Scope
- Menu navigation and option selection
- Balance inquiry functionality
- Credit account operations
- Debit account operations with validation
- Insufficient funds prevention
- Account balance persistence within session
- Program exit functionality
- Input validation for menu choices
- Input validation for monetary amounts

### Out of Scope
- Database persistence (data is in-memory only)
- Multi-user concurrency
- Security and authentication
- Performance benchmarking
- UI rendering details
- System crash recovery

---

## Test Cases

### Category 1: Menu Navigation & System Flow

| Test Case ID | Test Case Description | Pre-conditions | Test Steps | Expected Result | Actual Result | Status | Comments |
|---|---|---|---|---|---|---|---|
| TC-001 | Display Main Menu | Application started | 1. Run the application | Menu displays with options 1-4 (View Balance, Credit Account, Debit Account, Exit) | | | |
| TC-002 | Accept Valid Menu Choice - Option 1 | Main menu displayed | 1. Display menu<br>2. Enter choice: 1 | System accepts input and routes to View Balance operation | | | |
| TC-003 | Accept Valid Menu Choice - Option 2 | Main menu displayed | 1. Display menu<br>2. Enter choice: 2 | System accepts input and routes to Credit Account operation | | | |
| TC-004 | Accept Valid Menu Choice - Option 3 | Main menu displayed | 1. Display menu<br>2. Enter choice: 3 | System accepts input and routes to Debit Account operation | | | |
| TC-005 | Accept Valid Menu Choice - Option 4 | Main menu displayed | 1. Display menu<br>2. Enter choice: 4 | System accepts input, displays goodbye message, and terminates | | | |
| TC-006 | Reject Invalid Menu Choice - Non-numeric | Main menu displayed | 1. Display menu<br>2. Enter choice: 'A' | Error message displayed: "Invalid choice, please select 1-4."<br>Menu redisplays | | | |
| TC-007 | Reject Invalid Menu Choice - Out of Range | Main menu displayed | 1. Display menu<br>2. Enter choice: 5 | Error message displayed: "Invalid choice, please select 1-4."<br>Menu redisplays | | | |
| TC-008 | Reject Invalid Menu Choice - Zero | Main menu displayed | 1. Display menu<br>2. Enter choice: 0 | Error message displayed: "Invalid choice, please select 1-4."<br>Menu redisplays | | | |
| TC-009 | Menu Loop Continuation | Valid menu option completed | 1. Perform any operation<br>2. Operation completes | Menu redisplays for next selection | | | |
| TC-010 | Multiple Menu Loops | Program running | 1. Select option 1<br>2. Menu appears<br>3. Select option 2<br>4. Menu appears<br>5. Select option 1 | Menu returns after each operation and accepts new selections | | | |

### Category 2: View Balance Operation

| Test Case ID | Test Case Description | Pre-conditions | Test Steps | Expected Result | Actual Result | Status | Comments |
|---|---|---|---|---|---|---|---|
| TC-011 | View Initial Balance | Application freshly started | 1. Display menu<br>2. Select option 1 (View Balance) | Display shows: "Current balance: 001000.00" | | | Initial balance is $1,000.00 |
| TC-012 | View Balance After Credit | Account credited with $500 | 1. Perform credit operation ($500)<br>2. Select option 1 (View Balance) | Display shows updated balance: "Current balance: 001500.00" | | | Verifies balance persistence |
| TC-013 | View Balance After Debit | Account debited with $200 | 1. Perform debit operation ($200)<br>2. Select option 1 (View Balance) | Display shows updated balance: "Current balance: 000800.00" | | | Verifies balance persistence |
| TC-014 | View Balance Multiple Times | Account balance is known | 1. Select option 1 (View Balance)<br>2. Menu returns<br>3. Select option 1 again | Same balance displayed both times | | | Verifies balance consistency |
| TC-015 | View Balance Format | Balance is a numeric value | 1. Select option 1 (View Balance) | Balance displayed with format: "NNNNNNN.NN" (e.g., 001000.00) | | | Verifies decimal precision |

### Category 3: Credit Account Operation

| Test Case ID | Test Case Description | Pre-conditions | Test Steps | Expected Result | Actual Result | Status | Comments |
|---|---|---|---|---|---|---|---|
| TC-016 | Credit Account - Small Amount | Balance is $1,000.00 | 1. Select option 2 (Credit)<br>2. Enter amount: 100 | Message: "Amount credited. New balance: 001100.00" | | | Test typical credit operation |
| TC-017 | Credit Account - Large Amount | Balance is $1,000.00 | 1. Select option 2 (Credit)<br>2. Enter amount: 500000 | Message: "Amount credited. New balance: 501000.00" | | | Test large credit amount |
| TC-018 | Credit Account - Decimal Amount | Balance is $1,000.00 | 1. Select option 2 (Credit)<br>2. Enter amount: 250.50 | Message: "Amount credited. New balance: 001250.50" | | | Test decimal precision in input |
| TC-019 | Credit Account - Minimum Amount | Balance is $1,000.00 | 1. Select option 2 (Credit)<br>2. Enter amount: 1 | Message: "Amount credited. New balance: 001001.00" | | | Test minimum credit amount |
| TC-020 | Credit Account - Zero Amount | Balance is $1,000.00 | 1. Select option 2 (Credit)<br>2. Enter amount: 0 | Message: "Amount credited. New balance: 001000.00" | | | Zero credit has no effect |
| TC-021 | Credit Account - Fractional Cents | Balance is $1,000.00 | 1. Select option 2 (Credit)<br>2. Enter amount: 10.555 | System handles decimal places (behavior TBD - rounding/truncation) | | | Verify decimal handling |
| TC-022 | Credit Account - Balance Updated | Credit operation complete | 1. Credit account with $200<br>2. Select option 1 (View Balance) | New balance reflects credit: $1,200.00 | | | Verify persistence in storage |
| TC-023 | Credit Account - Menu Returns | Credit operation complete | 1. Complete credit operation | Menu redisplays for next choice | | | Verify program flow |
| TC-024 | Credit Account - Maximum Value | Balance is $1,000.00 | 1. Select option 2 (Credit)<br>2. Enter amount: 999999.99 | Message: "Amount credited. New balance: 1000999.99" | | | Test maximum decimal value |
| TC-025 | Multiple Credits Accumulate | Balance is $1,000.00 | 1. Credit $100<br>2. Credit $200<br>3. Credit $150 | Final balance should be $1,450.00<br>Each operation updates balance correctly | | | Test cumulative credits |

### Category 4: Debit Account Operation - Valid Cases

| Test Case ID | Test Case Description | Pre-conditions | Test Steps | Expected Result | Actual Result | Status | Comments |
|---|---|---|---|---|---|---|---|
| TC-026 | Debit Account - Standard Amount | Balance is $1,000.00 | 1. Select option 3 (Debit)<br>2. Enter amount: 300 | Message: "Amount debited. New balance: 000700.00" | | | Test typical debit operation |
| TC-027 | Debit Account - Small Amount | Balance is $1,000.00 | 1. Select option 3 (Debit)<br>2. Enter amount: 1 | Message: "Amount debited. New balance: 000999.00" | | | Test minimum debit amount |
| TC-028 | Debit Account - Large Amount | Balance is $1,000.00 | 1. Select option 3 (Debit)<br>2. Enter amount: 500 | Message: "Amount debited. New balance: 000500.00" | | | Test large debit amount |
| TC-029 | Debit Account - Decimal Amount | Balance is $1,000.00 | 1. Select option 3 (Debit)<br>2. Enter amount: 250.75 | Message: "Amount debited. New balance: 000749.25" | | | Test decimal precision |
| TC-030 | Debit Account - Exact Balance | Balance is $1,000.00 | 1. Select option 3 (Debit)<br>2. Enter amount: 1000 | Message: "Amount debited. New balance: 000000.00"<br>Balance becomes zero | | | Edge case: debit entire balance |
| TC-031 | Debit Account - Balance Updated | Debit operation complete | 1. Debit $300<br>2. Select option 1 (View Balance) | New balance reflects debit: $700.00 | | | Verify persistence in storage |
| TC-032 | Debit Account - Menu Returns | Debit operation complete | 1. Complete debit operation | Menu redisplays for next choice | | | Verify program flow |
| TC-033 | Multiple Debits Accumulate | Balance is $1,000.00 | 1. Debit $100<br>2. Debit $200<br>3. Debit $150 | Final balance should be $550.00<br>Each operation updates balance correctly | | | Test cumulative debits |
| TC-034 | Debit After Credit | Balance is $1,000.00 | 1. Credit $500<br>2. Debit $300 | Final balance should be $1,200.00<br>Operations performed sequentially | | | Test mixed operations |
| TC-035 | Debit - Zero Amount | Balance is $1,000.00 | 1. Select option 3 (Debit)<br>2. Enter amount: 0 | Message: "Amount debited. New balance: 001000.00"<br>Zero debit has no effect | | | Zero debit has no effect |

### Category 5: Debit Account Operation - Insufficient Funds Cases

| Test Case ID | Test Case Description | Pre-conditions | Test Steps | Expected Result | Actual Result | Status | Comments |
|---|---|---|---|---|---|---|---|
| TC-036 | Debit Account - Insufficient Funds | Balance is $1,000.00 | 1. Select option 3 (Debit)<br>2. Enter amount: 2000 | Error message: "Insufficient funds for this debit."<br>Balance unchanged: $1,000.00 | | | Business rule: prevent overdraft |
| TC-037 | Debit Account - Just Over Balance | Balance is $1,000.00 | 1. Select option 3 (Debit)<br>2. Enter amount: 1000.01 | Error message: "Insufficient funds for this debit."<br>Balance unchanged: $1,000.00 | | | Test boundary condition |
| TC-038 | Insufficient Funds - Balance Unchanged | Insufficient funds error displayed | 1. Attempt debit of $2000 (insufficient)<br>2. Select option 1 (View Balance) | Balance remains at original amount ($1,000.00) | | | Verify no partial debit occurred |
| TC-039 | Menu After Insufficient Funds | Insufficient funds error displayed | 1. Attempt invalid debit<br>2. Error message shown | Menu redisplays for next choice | | | Verify program continues |
| TC-040 | Multiple Failed Debits | Multiple insufficient funds attempts | 1. Attempt debit $2000 (fail)<br>2. Attempt debit $3000 (fail)<br>3. View balance | Balance unchanged at $1,000.00<br>All attempts rejected | | | Verify protection works multiple times |
| TC-041 | Valid Debit After Failed Debit | Previous insufficient funds attempt | 1. Attempt debit $2000 (fail)<br>2. Debit $300 (valid) | First attempt rejected<br>Second attempt succeeds: balance = $700.00 | | | Verify system recovers |
| TC-042 | Debit After Balance Depletion | Multiple valid debits executed | 1. Debit $600<br>2. Balance now $400<br>3. Attempt debit $500 | Debit $500 is rejected: insufficient funds | | | Test validation at any balance level |

### Category 6: Balance Persistence & State Management

| Test Case ID | Test Case Description | Pre-conditions | Test Steps | Expected Result | Actual Result | Status | Comments |
|---|---|---|---|---|---|---|---|
| TC-043 | Balance Persists Across Operations | Multiple operations performed | 1. Credit $500 (balance = $1,500)<br>2. View balance<br>3. Debit $200 (balance = $1,300)<br>4. View balance | Each view shows correct updated balance | | | Verify state management |
| TC-044 | Balance Not Reset Between Operations | Operations sequence | 1. Perform credit<br>2. Perform debit<br>3. Perform credit | Balance accumulates correctly without reset | | | Verify no state reset between ops |
| TC-045 | Storage Balance Initial State | Application starts | 1. Run application<br>2. View balance | Initial balance is $1,000.00 | | | Verify initial state |
| TC-046 | Multiple Session Operations | Long sequence of operations | 1. Perform 10+ mixed operations<br>2. View balance after each | Each operation correctly updates balance<br>No drift or inconsistency | | | Stress test: state consistency |

### Category 7: Amount Input Validation

| Test Case ID | Test Case Description | Pre-conditions | Test Steps | Expected Result | Actual Result | Status | Comments |
|---|---|---|---|---|---|---|---|
| TC-047 | Accept Numeric Integer Amount | Credit/Debit menu displayed | 1. Select operation<br>2. Enter amount: 500 | Amount accepted and processed | | | Test integer input |
| TC-048 | Accept Numeric Decimal Amount | Credit/Debit menu displayed | 1. Select operation<br>2. Enter amount: 500.50 | Amount accepted with decimal precision | | | Test decimal input |
| TC-049 | Reject Non-numeric Amount | Credit/Debit menu displayed | 1. Select operation<br>2. Enter amount: ABC | System behavior TBD (may reject or hang) | | | Behavior needs clarification |
| TC-050 | Reject Negative Amount | Credit/Debit menu displayed | 1. Select operation<br>2. Enter amount: -500 | System behavior TBD | | | Behavior needs clarification |
| TC-051 | Handle Very Large Amount | Credit operation | 1. Select option 2 (Credit)<br>2. Enter amount: 9999999 | System should handle or reject gracefully | | | Behavior needs clarification |
| TC-052 | Accept Zero Amount | Credit operation | 1. Select option 2 (Credit)<br>2. Enter amount: 0 | Amount accepted; balance unchanged | | | Zero is valid per requirements |

### Category 8: Operation Type Communication

| Test Case ID | Test Case Description | Pre-conditions | Test Steps | Expected Result | Actual Result | Status | Comments |
|---|---|---|---|---|---|---|---|
| TC-053 | View Balance - Operation Type | Menu choice 1 selected | 1. Select option 1<br>2. Observe internal operation | 'TOTAL ' operation type passed to Operations module | | | Integration test: message passing |
| TC-054 | Credit - Operation Type | Menu choice 2 selected | 1. Select option 2<br>2. Enter amount<br>3. Observe internal operation | 'CREDIT' operation type passed to Operations module | | | Integration test: message passing |
| TC-055 | Debit - Operation Type | Menu choice 3 selected | 1. Select option 3<br>2. Enter amount<br>3. Observe internal operation | 'DEBIT ' operation type passed to Operations module | | | Integration test: message passing |
| TC-056 | READ Operation Called for Balance | View or Debit operation | 1. Perform operation requiring read<br>2. Observe data module | READ operation passed to data module | | | Integration test: data retrieval |
| TC-057 | WRITE Operation Called for Update | Credit or Debit operation | 1. Perform operation requiring write<br>2. Observe data module | WRITE operation passed to data module with new balance | | | Integration test: data storage |

### Category 9: Module Integration

| Test Case ID | Test Case Description | Pre-conditions | Test Steps | Expected Result | Actual Result | Status | Comments |
|---|---|---|---|---|---|---|---|
| TC-058 | main.cob Calls operations.cob | Menu option selected | 1. Select any menu option (1-3)<br>2. Observe module calls | main.cob successfully calls Operations module | | | Test intermodule communication |
| TC-059 | operations.cob Calls data.cob | Operation requires data access | 1. Perform any operation<br>2. Observe module calls | Operations module successfully calls DataProgram | | | Test intermodule communication |
| TC-060 | GOBACK Returns Control | Operation completes | 1. Perform any operation<br>2. Wait for menu | Control returns from called module to caller | | | Test program flow control |
| TC-061 | LINKAGE SECTION Parameters Passed | Operation performed | 1. Perform operation<br>2. Monitor parameters | Operation type and balance correctly passed via LINKAGE | | | Test data exchange |
| TC-062 | LINKAGE SECTION Parameters Returned | Data operation completes | 1. Perform READ operation<br>2. Check returned balance | Balance value correctly returned to caller | | | Test data exchange |

### Category 10: Edge Cases & Boundary Testing

| Test Case ID | Test Case Description | Pre-conditions | Test Steps | Expected Result | Actual Result | Status | Comments |
|---|---|---|---|---|---|---|---|
| TC-063 | Credit to Maximum Possible Balance | Balance is high | 1. Credit maximum decimal value<br>2. View balance | System handles without overflow | | | Behavior TBD: system limits |
| TC-064 | Debit to Minimum Possible Balance | Balance is any value | 1. Debit to exactly zero<br>2. View balance | Balance shows 000000.00 | | | Test zero balance state |
| TC-065 | Decimal Precision - 2 Places | Credit/debit with cents | 1. Credit $100.5 (one decimal)<br>2. View balance | System handles: may round or extend to 2 decimals | | | Verify decimal handling |
| TC-066 | Very Small Amount | Debit with cents | 1. Debit $0.01 from $1,000<br>2. View balance | Balance becomes $999.99 | | | Test minimum monetary unit |
| TC-067 | Sequential Operations Type Changes | Multiple operations | 1. Credit → View → Debit → View → Credit<br>2. Each operation completes | System correctly handles operation type changes | | | Test operation routing |

### Category 11: Error Recovery & Resilience

| Test Case ID | Test Case Description | Pre-conditions | Test Steps | Expected Result | Actual Result | Status | Comments |
|---|---|---|---|---|---|---|---|
| TC-068 | Recovery After Invalid Menu | Invalid choice entered | 1. Enter invalid menu choice<br>2. Enter valid choice | Error shown, menu redisplays, valid choice accepted | | | Test error handling |
| TC-069 | Recovery After Insufficient Funds | Debit fails | 1. Attempt invalid debit<br>2. Perform valid debit | Error shown, subsequent valid operation works | | | Test error recovery |
| TC-070 | Continued Operation After Error | Multiple operations | 1. Enter errors/failed ops<br>2. Perform valid operations | System continues to function correctly | | | Test system resilience |
| TC-071 | State Consistency After Error | Error condition occurred | 1. Trigger error<br>2. View balance | Balance unchanged from before error | | | Verify atomicity of operations |

### Category 12: Business Logic Validation

| Test Case ID | Test Case Description | Pre-conditions | Test Steps | Expected Result | Actual Result | Status | Comments |
|---|---|---|---|---|---|---|---|
| TC-072 | Debit Validation Rule Applied | Debit attempted | 1. Check debit code<br>2. Confirm validation: Balance >= Amount | Validation occurs before debit | | | Verify business rule enforcement |
| TC-073 | Credit No Validation Needed | Credit attempted | 1. Check credit code<br>2. Confirm credit has no amount validation | Credit always succeeds (no validation) | | | Verify credit is unrestricted |
| TC-074 | Balance Initial Value Correct | Application starts | 1. View balance on startup | Balance is exactly $1,000.00 | | | Verify initialization value |
| TC-075 | Monetary Precision Maintained | Multiple operations | 1. Perform operations with cent amounts<br>2. Verify precision throughout | All operations maintain 2-decimal precision | | | Verify data type handling |


---

## Test Execution Summary Template

### Test Execution Report

**Execution Date:** _______________  
**Executed By:** _______________  
**Environment:** COBOL (Original) | Node.js (Migrated)  
**Total Test Cases:** 75  
**Passed:** _____ | **Failed:** _____ | **Blocked:** _____ | **Not Run:** _____  
**Pass Rate:** _____%  

### Summary by Category

| Category | Total Cases | Passed | Failed | Pass Rate |
|----------|-------------|--------|--------|-----------|
| Menu Navigation & System Flow | 10 | | | |
| View Balance Operation | 5 | | | |
| Credit Account Operation | 10 | | | |
| Debit Account Operation - Valid | 10 | | | |
| Debit Account Operation - Insufficient Funds | 7 | | | |
| Balance Persistence & State | 4 | | | |
| Amount Input Validation | 6 | | | |
| Operation Type Communication | 5 | | | |
| Module Integration | 5 | | | |
| Edge Cases & Boundary Testing | 5 | | | |
| Error Recovery & Resilience | 4 | | | |
| Business Logic Validation | 4 | | | |
| **TOTAL** | **75** | | | |

---

## Key Test Scenarios for Business Stakeholder Sign-Off

These are the critical test cases that demonstrate full business requirement compliance:

### Scenario 1: Normal Balance Inquiry
**Test Cases:** TC-011, TC-012, TC-013  
**Business Value:** Demonstrates that users can accurately view their current account balance at any time  
**Success Criteria:** Balance displays correctly with proper formatting

### Scenario 2: Credit Operations
**Test Cases:** TC-016, TC-017, TC-018, TC-025  
**Business Value:** Demonstrates that funds can be added to student accounts correctly and persistently  
**Success Criteria:** 
- Credits of any amount are accepted
- Balance updates immediately
- Balance persists across operations

### Scenario 3: Debit Operations with Validation
**Test Cases:** TC-026, TC-027, TC-030, TC-034, TC-036, TC-037  
**Business Value:** Demonstrates that overdraft protection is working correctly  
**Success Criteria:**
- Valid debits are processed
- Invalid debits (insufficient funds) are rejected
- Balance never goes negative
- Rejected transactions leave balance unchanged

### Scenario 4: Menu-Driven User Interface
**Test Cases:** TC-001 through TC-010  
**Business Value:** Demonstrates that the system is easy to use with clear menu options  
**Success Criteria:**
- Menu displays clearly
- User can navigate between options
- System rejects invalid choices
- User can exit gracefully

### Scenario 5: Data Integrity & Persistence
**Test Cases:** TC-043, TC-044, TC-045, TC-046  
**Business Value:** Demonstrates that account balance data is accurate and consistent  
**Success Criteria:**
- Balance persists across all operations
- No data loss or corruption
- State remains consistent

---

## Mapping Test Cases to Business Requirements

### Business Requirement 1: "Users can view their account balance"
**Related Test Cases:** TC-011, TC-012, TC-013, TC-014, TC-015  
**Validation Method:** Automated or manual test execution

### Business Requirement 2: "Users can credit their account with any amount"
**Related Test Cases:** TC-016 through TC-025  
**Validation Method:** Automated or manual test execution

### Business Requirement 3: "Users can debit their account only if sufficient funds exist"
**Related Test Cases:** TC-026 through TC-042  
**Validation Method:** Automated or manual test execution (critical for financial system)

### Business Requirement 4: "System prevents overdrafts and negative balances"
**Related Test Cases:** TC-036, TC-037, TC-038, TC-039, TC-040, TC-041, TC-042  
**Validation Method:** Critical path testing, automated

### Business Requirement 5: "Account balance persists across operations within a session"
**Related Test Cases:** TC-043, TC-044, TC-045, TC-046  
**Validation Method:** Automated state verification

### Business Requirement 6: "User interface is menu-driven and intuitive"
**Related Test Cases:** TC-001 through TC-010  
**Validation Method:** Usability testing, manual verification

### Business Requirement 7: "System recovers gracefully from errors"
**Related Test Cases:** TC-068, TC-069, TC-070, TC-071  
**Validation Method:** Error injection testing

---

## Node.js Migration Test Mapping

When migrating to Node.js, these test cases should be converted to automated unit and integration tests:

### Unit Tests (Test Framework: Jest/Mocha)
- TC-016 through TC-025: Credit operation logic
- TC-026 through TC-035: Debit operation logic (valid cases)
- TC-036 through TC-042: Debit validation logic
- TC-063 through TC-067: Edge cases and boundary conditions
- TC-074, TC-075: Business logic validation

### Integration Tests
- TC-001 through TC-010: Menu navigation and routing
- TC-011 through TC-015: View balance integration
- TC-043 through TC-046: State persistence
- TC-053 through TC-062: Module communication
- TC-058 through TC-062: API endpoint integration

### End-to-End Tests
- Scenario 1: Balance Inquiry flow
- Scenario 2: Credit flow
- Scenario 3: Debit flow with validation
- Scenario 4: Error recovery flows
- TC-025, TC-033, TC-034: Multiple operation sequences

### API Test Cases (For REST API)
Suggested API endpoints and their corresponding test cases:

```
GET /balance
  - TC-011, TC-012, TC-013, TC-014, TC-015

POST /credit
  - TC-016 through TC-025
  - Request: { amount: number }
  - Response: { success: boolean, newBalance: number, message: string }

POST /debit
  - TC-026 through TC-042
  - Request: { amount: number }
  - Response: { success: boolean, newBalance?: number, message: string }

GET /history (Future feature)
  - Would support transaction auditing
```

---

## Test Execution Instructions

### For COBOL Application Testing

1. **Compile the Application**
   ```bash
   cd /workspaces/12-modernize
   cobc -x src/cobol/main.cob src/cobol/operations.cob src/cobol/data.cob -o accountsystem
   ```

2. **Execute Test Cases**
   - For manual testing: Run `./accountsystem` and follow test steps
   - For automated testing: Create shell script that pipes input to executable

3. **Document Results**
   - Fill in "Actual Result" column
   - Mark "Status" as Pass/Fail
   - Add any "Comments" or observations

### For Node.js Application Testing

1. **Install Dependencies**
   ```bash
   npm install
   npm install --save-dev jest
   ```

2. **Create Test Files**
   - `src/__tests__/balance.test.js` - View Balance tests
   - `src/__tests__/credit.test.js` - Credit operation tests
   - `src/__tests__/debit.test.js` - Debit operation tests with validation
   - `src/__tests__/integration.test.js` - Integration tests
   - `src/__tests__/e2e.test.js` - End-to-end tests

3. **Execute Tests**
   ```bash
   npm test
   npm test -- --coverage
   ```

4. **Generate Test Report**
   ```bash
   npm test -- --testResultsProcessor=./jest-reporter.js
   ```

---

## Known Test Gaps & TBD Items

The following test cases have unclear expected behavior and should be clarified with business stakeholders:

| Test Case | Issue | Clarification Needed |
|-----------|-------|---------------------|
| TC-049 | Non-numeric input handling | Should system reject, prompt for retry, or crash? |
| TC-050 | Negative amount handling | Should negative amounts be accepted? Used for reverse operations? |
| TC-051 | Very large amount handling | Maximum balance limit? Decimal overflow? |
| TC-065 | Decimal precision | Rounding vs. truncation for amounts like $100.555? |

---

## Traceability Matrix

This test plan provides traceability between:
1. **Business Requirements** → Test Cases
2. **Source Code Modules** → Test Cases
3. **User Interactions** → Test Cases
4. **Business Rules** → Test Cases

### Module Coverage

| Module | Purpose | Test Cases |
|--------|---------|-----------|
| main.cob | Menu UI & routing | TC-001-010, TC-053-055 |
| operations.cob | Business logic | TC-016-042, TC-068-073 |
| data.cob | Data persistence | TC-056-057, TC-061-062, TC-043-046 |

### Business Rule Coverage

| Business Rule | Test Cases |
|---------------|-----------|
| Initial balance = $1,000.00 | TC-011, TC-074 |
| Credit: unrestricted | TC-016-025 |
| Debit: requires sufficient funds | TC-026-042 |
| Prevent negative balance | TC-036-042 |
| Decimal precision = 2 places | TC-018-019, TC-029, TC-065-066, TC-075 |
| State persistence | TC-043-046 |

---

## Sign-Off Section

### Business Stakeholder Approval

**Stakeholder Name:** _______________  
**Title:** _______________  
**Organization:** _______________  
**Approval Date:** _______________  

**Signature:** _______________  

**Comments/Notes:**  
_________________________________________________________________  
_________________________________________________________________  
_________________________________________________________________  

### QA Lead Approval

**QA Lead Name:** _______________  
**Department:** _______________  
**Approval Date:** _______________  

**Signature:** _______________  

**Comments/Notes:**  
_________________________________________________________________  
_________________________________________________________________  
_________________________________________________________________  

---

## Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-12-08 | Copilot | Initial test plan creation from COBOL application |
| | | | Includes 75 comprehensive test cases |
| | | | Organized into 12 categories |
| | | | Includes Node.js migration mapping |

---

**End of Test Plan**
