# Test Plan Quick Reference

**File:** `docs/TESTPLAN.md`

## Quick Test Case Index

### 🔍 Finding Test Cases by Feature

**View Balance**
- TC-011 through TC-015 (5 cases)
- Key test: TC-011 (Initial balance view)

**Credit Account**
- TC-016 through TC-025 (10 cases)
- Key test: TC-025 (Multiple credits accumulate)

**Debit Account (Valid)**
- TC-026 through TC-035 (10 cases)
- Key test: TC-030 (Debit exact balance)

**Debit Account (Insufficient Funds)**
- TC-036 through TC-042 (7 cases)
- Key test: TC-036 (Insufficient funds rejection)

**Menu Navigation**
- TC-001 through TC-010 (10 cases)
- Key test: TC-001 (Display menu)

**Input Validation**
- TC-047 through TC-052 (6 cases)
- Key test: TC-049 (Reject non-numeric)

**Data Persistence**
- TC-043 through TC-046 (4 cases)
- Key test: TC-043 (Balance persists)

**Module Integration**
- TC-053 through TC-062 (10 cases)
- Key test: TC-058 (main.cob calls operations.cob)

**Edge Cases**
- TC-063 through TC-067 (5 cases)
- Key test: TC-064 (Debit to zero)

**Error Recovery**
- TC-068 through TC-071 (4 cases)
- Key test: TC-069 (Recovery after insufficient funds)

**Business Logic**
- TC-072 through TC-075 (4 cases)
- Key test: TC-072 (Debit validation applied)

---

## Critical Path Tests (Must Pass)

For business sign-off, these tests MUST pass:

1. **TC-011** - View balance shows $1,000.00
2. **TC-016** - Credit account increases balance
3. **TC-026** - Valid debit decreases balance
4. **TC-036** - Insufficient funds rejection works
5. **TC-043** - Balance persists across operations
6. **TC-001** - Menu displays correctly

---

## Test Execution Checklist

### Pre-Execution
- [ ] Application compiled successfully
- [ ] Test environment ready
- [ ] Test data verified (initial balance = $1,000.00)
- [ ] Test case document printed or opened
- [ ] Result documentation sheets ready

### During Execution
- [ ] Execute test cases in category order
- [ ] Record Actual Result for each test
- [ ] Mark Status: Pass or Fail
- [ ] Note any Comments or issues
- [ ] Keep initial balance at $1,000.00 for next category

### Post-Execution
- [ ] Review all results
- [ ] Calculate pass rate
- [ ] Identify failed tests
- [ ] Document root causes
- [ ] Prepare summary report

---

## Common Test Sequences

### Scenario A: Complete User Journey
1. TC-001: Display menu
2. TC-011: View balance ($1,000.00)
3. TC-016: Credit $500 (new balance $1,500.00)
4. TC-026: Debit $300 (new balance $1,200.00)
5. TC-012: View balance ($1,200.00)
6. TC-005: Exit program

**Expected Time:** ~5 minutes  
**Key Validation:** Balance accuracy throughout

### Scenario B: Overdraft Prevention
1. TC-001: Display menu
2. TC-026: Debit $700 (valid, balance = $300.00)
3. TC-036: Debit $500 (invalid, insufficient funds)
4. TC-038: View balance (should be $300.00, unchanged)
5. TC-041: Debit $200 (valid, balance = $100.00)

**Expected Time:** ~3 minutes  
**Key Validation:** Funds check works correctly

### Scenario C: State Persistence
1. TC-001: Display menu
2. TC-016: Credit $250 → Balance = $1,250.00
3. TC-012: View balance → Should show $1,250.00
4. TC-026: Debit $150 → Balance = $1,100.00
5. TC-012: View balance → Should show $1,100.00
6. TC-016: Credit $100 → Balance = $1,200.00
7. TC-012: View balance → Should show $1,200.00

**Expected Time:** ~5 minutes  
**Key Validation:** No balance resets or losses

---

## Expected Behavior Reference

| Operation | Input | Expected Behavior |
|-----------|-------|------------------|
| View Balance | Menu: 1 | Display current balance with format NNNNNNN.NN |
| Credit | Amount: N | Add amount to balance, display new balance |
| Debit (Valid) | Amount: N (≤ balance) | Subtract amount, display new balance |
| Debit (Invalid) | Amount: N (> balance) | Show error, balance unchanged |
| Invalid Menu | Choice: 0, 5, A | Show error, redisplay menu |
| Exit | Menu: 4 | Show goodbye message, terminate |

---

## Troubleshooting During Testing

### Problem: Balance not updating after credit
- [ ] Verify WRITE operation was called
- [ ] Check data module is receiving new balance
- [ ] Confirm balance view operation (TC-012)

### Problem: Insufficient funds check not working
- [ ] Verify debit amount > current balance
- [ ] Check error message displays
- [ ] Confirm balance unchanged (TC-038)

### Problem: Menu not redisplaying after operation
- [ ] Check program termination (may have crashed)
- [ ] Verify GOBACK statement in operations module
- [ ] Check CONTINUE-FLAG logic in main module

### Problem: Balance shows wrong format
- [ ] Verify decimal places are exactly 2
- [ ] Check leading zeros are displayed
- [ ] Example: $1,250.75 should display as "001250.75"

---

## Test Case Categories at a Glance

| Category | Cases | Priority | Time |
|----------|-------|----------|------|
| Menu Navigation | TC-001-010 | Critical | 10 min |
| View Balance | TC-011-015 | Critical | 5 min |
| Credit Operations | TC-016-025 | Critical | 15 min |
| Debit (Valid) | TC-026-035 | Critical | 15 min |
| Debit (Insufficient) | TC-036-042 | Critical | 10 min |
| State Persistence | TC-043-046 | Critical | 10 min |
| Input Validation | TC-047-052 | Medium | 10 min |
| Operations Integration | TC-053-062 | Medium | 15 min |
| Edge Cases | TC-063-067 | Medium | 10 min |
| Error Recovery | TC-068-071 | Medium | 10 min |
| Business Logic | TC-072-075 | High | 10 min |

**Total Estimated Time:** ~120 minutes (2 hours)

---

## Sign-Off Template

```
Test Execution Report
Executed By: ________________
Date: ________________
Environment: [ ] COBOL [ ] Node.js

Results:
- Total Cases: 75
- Passed: ____
- Failed: ____
- Pass Rate: ___%

Critical Cases (TC-011, TC-016, TC-026, TC-036, TC-043, TC-001):
[ ] All Passed
[ ] Some Failed (list): _______________________

Business Sign-off:
[ ] Approved - Ready for production
[ ] Conditional - Needs fixes (see notes below)
[ ] Rejected - Major issues found

Notes:
_____________________________________________________________
_____________________________________________________________
_____________________________________________________________

Signed: __________________ Date: _______________
```

---

## For Node.js Developers

When converting to Node.js, map test cases as follows:

**Unit Tests (Jest)**
```
describe('Credit Operations', () => {
  test('TC-016: Credit account - small amount', () => { ... });
  test('TC-017: Credit account - large amount', () => { ... });
  // ... more credit tests
});

describe('Debit Operations', () => {
  test('TC-026: Debit account - standard amount', () => { ... });
  test('TC-036: Debit account - insufficient funds', () => { ... });
  // ... more debit tests
});
```

**Integration Tests**
```
describe('API Integration', () => {
  test('TC-053: View balance returns correct balance', () => { ... });
  test('TC-054: Credit operation updates data module', () => { ... });
  // ... more integration tests
});
```

**E2E Tests**
```
describe('User Journey', () => {
  test('Scenario A: Complete user journey', () => { ... });
  test('Scenario B: Overdraft prevention', () => { ... });
  test('Scenario C: State persistence', () => { ... });
});
```

---

**Last Updated:** 2026-12-08  
**Version:** 1.0
