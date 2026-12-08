# COBOL Program Documentation

## Overview
This documentation covers the COBOL-based student account management system. The system implements core banking operations for student accounts, including balance inquiries, credit transactions, and debit transactions. The application is designed with a modular architecture separating user interface, business logic, and data persistence layers.

---

## File Structure

| File | Purpose | Type |
|------|---------|------|
| `main.cob` | Entry point and user interface | Main Program |
| `operations.cob` | Business logic for account operations | Utility Program |
| `data.cob` | Data persistence and account storage | Data Handler |

---

## COBOL Files Documentation

### 1. **main.cob** - Main Program
**Program ID:** `MainProgram`

#### Purpose
Serves as the entry point for the student account management system. Provides an interactive menu-driven interface that allows users to perform account operations.

#### Key Functions
- **Menu Display**: Displays a main menu with four options for account management
- **User Input Handling**: Accepts and validates user choices (1-4)
- **Operation Routing**: Routes user selections to the appropriate operations module
- **Program Flow Control**: Maintains a loop until the user chooses to exit

#### Working Storage Variables
| Variable | Type | Initial Value | Purpose |
|----------|------|---------------|---------|
| `USER-CHOICE` | Numeric (1 digit) | 0 | Stores the user's menu selection |
| `CONTINUE-FLAG` | Alphanumeric (3 chars) | 'YES' | Controls the main program loop |

#### Menu Options
```
1. View Balance      → Calls Operations with 'TOTAL ' parameter
2. Credit Account    → Calls Operations with 'CREDIT' parameter
3. Debit Account     → Calls Operations with 'DEBIT ' parameter
4. Exit             → Sets CONTINUE-FLAG to 'NO' and terminates
```

#### Business Logic
- Loops continuously until user selects option 4
- Uses `EVALUATE` statement for menu option selection
- Displays helpful instructions and error messages
- Provides graceful exit with goodbye message

---

### 2. **operations.cob** - Business Logic Module
**Program ID:** `Operations`

#### Purpose
Implements the core business logic for student account operations. Processes three types of transactions: balance inquiries, credit transactions, and debit transactions. Acts as the intermediary between the user interface and data storage.

#### Key Functions

##### 1. **View Balance** (TOTAL Operation)
- **Input Parameter:** `'TOTAL '`
- **Operation:**
  - Calls the data module to read current account balance
  - Displays the current balance to the user
- **Validation:** None required

##### 2. **Credit Account** (CREDIT Operation)
- **Input Parameter:** `'CREDIT'`
- **Operation:**
  1. Prompts user to enter the credit amount
  2. Accepts the amount input
  3. Retrieves current balance from data module
  4. Adds the amount to the current balance
  5. Writes the new balance back to data storage
  6. Displays confirmation with updated balance
- **Business Rules:**
  - No upper limit on credit amount
  - Credit operations are always allowed
  - Balance is updated immediately

##### 3. **Debit Account** (DEBIT Operation)
- **Input Parameter:** `'DEBIT '`
- **Operation:**
  1. Prompts user to enter the debit amount
  2. Accepts the amount input
  3. Retrieves current balance from data module
  4. Validates that sufficient funds exist
  5. If valid: Subtracts amount and updates balance
  6. If invalid: Displays error message and prevents transaction
- **Business Rules:**
  - **Funds Validation:** Debit amount must not exceed current balance
  - **Insufficient Funds Protection:** Transaction is rejected if balance is insufficient
  - **Prevention of Overdrafts:** The system prevents negative account balances

#### Working Storage Variables
| Variable | Type | Initial Value | Purpose |
|----------|------|---------------|---------|
| `OPERATION-TYPE` | Alphanumeric (6 chars) | — | Stores the passed operation type |
| `AMOUNT` | Decimal (6 digits + 2 decimals) | — | Temporarily stores transaction amount |
| `FINAL-BALANCE` | Decimal (6 digits + 2 decimals) | 1000.00 | Current account balance |

#### Communication Protocol
- **Called By:** `main.cob`
- **Receives:** Operation type string via LINKAGE SECTION
- **Calls:** `DataProgram` with operation type ('READ' or 'WRITE') and balance value
- **Returns:** Control to caller via GOBACK

---

### 3. **data.cob** - Data Persistence Module
**Program ID:** `DataProgram`

#### Purpose
Manages all data storage and retrieval for the student account system. Provides a simple in-memory data persistence layer that maintains account balance information across program invocations within a session.

#### Key Functions

##### 1. **READ Operation**
- **Purpose:** Retrieve the current account balance
- **Input:** `'READ'` operation type
- **Output:** Copies stored balance to LINKAGE SECTION variable
- **Operation:** Transfers value from `STORAGE-BALANCE` to the BALANCE parameter

##### 2. **WRITE Operation**
- **Purpose:** Update the account balance with a new value
- **Input:** `'WRITE'` operation type and new balance value
- **Output:** Updates internal storage
- **Operation:** Copies the BALANCE parameter value to `STORAGE-BALANCE`

#### Working Storage Variables
| Variable | Type | Initial Value | Purpose |
|----------|------|---------------|---------|
| `STORAGE-BALANCE` | Decimal (6 digits + 2 decimals) | 1000.00 | Persistent balance storage |
| `OPERATION-TYPE` | Alphanumeric (6 chars) | — | Stores received operation type |

#### Linkage Section (External Interface)
| Variable | Type | Purpose |
|----------|------|---------|
| `PASSED-OPERATION` | Alphanumeric (6 chars) | Receives operation type from caller |
| `BALANCE` | Decimal (6 digits + 2 decimals) | Receives/returns balance value |

#### Communication Protocol
- **Called By:** `operations.cob`
- **Receives:** Operation type and balance value via LINKAGE SECTION
- **Returns:** Updated balance via LINKAGE SECTION or current balance when reading
- **Exit Method:** GOBACK to caller

---

## Business Rules for Student Accounts

### Core Business Rules

#### 1. **Account Balance Management**
- **Initial Balance:** $1,000.00
- **Decimal Precision:** Balances are stored with 2 decimal places (cents)
- **Data Type:** Numeric (6 digits whole + 2 decimal places)

#### 2. **Credit Operations**
- **Restrictions:** None - credit operations are always allowed
- **Validation:** Only amount format validation
- **Effect:** Increases account balance immediately
- **Maximum Amount:** No technical limit (up to 999,999.99)

#### 3. **Debit Operations**
- **Core Restriction:** Insufficient funds prevention
- **Validation Rules:**
  - Requested debit amount must be ≤ current balance
  - System prevents overdraft/negative balance scenarios
- **Effect:** Decreases account balance only if funds are sufficient
- **Maximum Amount:** Limited by current balance

#### 4. **Account Protection**
- **Overdraft Prevention:** Debit transactions that would result in negative balance are rejected
- **Error Handling:** User receives clear message when transaction cannot be completed
- **Data Integrity:** Balance is only updated after validation confirms transaction validity

#### 5. **Transaction Processing**
- **Atomicity:** Each operation (READ/WRITE) is treated as a complete action
- **Immediacy:** Balance updates take effect immediately upon successful debit or credit
- **Consistency:** Balance state is maintained across multiple operations within a session

#### 6. **User Interaction**
- **Input Validation:** Numeric inputs must match expected format (1 digit for menu, numeric for amounts)
- **Error Messages:** System provides descriptive feedback for invalid operations
- **User Guidance:** Menu options are clearly displayed with numbered selections

---

## Program Flow Diagram

```
START (main.cob)
  ↓
Display Menu
  ↓
Accept User Choice
  ↓
  ├─→ Choice = 1 → Call Operations('TOTAL ')
  │                  ↓
  │                  Read Current Balance (data.cob)
  │                  Display Balance
  │                  ↓
  │
  ├─→ Choice = 2 → Call Operations('CREDIT')
  │                  ↓
  │                  Input: Amount
  │                  Read Current Balance (data.cob)
  │                  ADD Amount to Balance
  │                  Write New Balance (data.cob)
  │                  Display Confirmation
  │                  ↓
  │
  ├─→ Choice = 3 → Call Operations('DEBIT ')
  │                  ↓
  │                  Input: Amount
  │                  Read Current Balance (data.cob)
  │                  IF Balance >= Amount
  │                     Subtract Amount from Balance
  │                     Write New Balance (data.cob)
  │                     Display Confirmation
  │                  ELSE
  │                     Display Error: Insufficient Funds
  │                  ↓
  │
  └─→ Choice = 4 → Set CONTINUE-FLAG = 'NO'
                      ↓
Loop Back to Menu or EXIT
  ↓
Display Goodbye Message
  ↓
END
```

---

## Technical Specifications

### Language & Format
- **Language:** COBOL (COmmon Business-Oriented Language)
- **Standard:** Legacy COBOL
- **Comment Format:** `*` in column 7

### Data Types Used
- **Numeric Edited (PIC 9):** For menu choices
- **Packed Decimal (PIC 9(6)V99):** For monetary amounts (balance, amounts)
- **Alphanumeric (PIC X(n)):** For operation type strings

### Program Organization
- **Modular Design:** Three separate programs with distinct responsibilities
- **Interprogram Communication:** Uses CALL statement with LINKAGE SECTION
- **Exit Method:** GOBACK to return control to caller

---

## Testing Considerations

### Test Scenarios

#### Balance Inquiry
1. Start program and select "View Balance"
2. Verify correct initial balance of $1,000.00 is displayed

#### Credit Operations
1. Select "Credit Account"
2. Test with various amounts ($100, $500, $999,999.99)
3. Verify balance increases correctly
4. Verify new balance persists for subsequent operations

#### Debit Operations - Valid Cases
1. Select "Debit Account"
2. Test with amount less than current balance
3. Verify balance decreases correctly
4. Verify transaction completes successfully

#### Debit Operations - Invalid Cases (Insufficient Funds)
1. Select "Debit Account"
2. Attempt debit amount greater than current balance
3. Verify error message is displayed
4. Verify balance remains unchanged (transaction rejected)
5. Verify subsequent transactions still work correctly

#### Edge Cases
1. Debit exactly equal to current balance (should succeed)
2. Debit with $0.01 when balance is $0.00 (should fail)
3. Invalid menu selections (non-numeric or out of range)

---

## Known Limitations & Future Improvements

### Current Limitations
1. **In-Memory Storage:** Balances are lost when program terminates (no persistent database)
2. **Single Account:** System handles only one student account at a time
3. **No Authentication:** No user identification or security verification
4. **No Audit Trail:** No transaction history or logging
5. **Fixed Initial Balance:** Cannot create accounts with custom starting balances
6. **No Transaction Timestamps:** Operations are not timestamped

### Recommended Modernization
- Migrate to a relational database (PostgreSQL, Oracle, etc.)
- Implement RESTful API for account operations
- Add authentication and authorization
- Implement transaction logging and audit trails
- Support multiple student accounts with account IDs
- Add input validation and error handling improvements
- Consider migration to Java/Python with modern frameworks

---

## Maintenance Notes

### Common Operations
- **To Change Initial Balance:** Modify `STORAGE-BALANCE VALUE 1000.00` in `data.cob`
- **To Add Menu Options:** Add WHEN clauses in `main.cob` and implement corresponding operations
- **To Modify Validation Rules:** Update conditions in `operations.cob` DEBIT logic

### Troubleshooting
- **Balance Not Updating:** Verify WRITE operation is being called after operations
- **Program Loops Infinitely:** Check CONTINUE-FLAG logic in main loop
- **Compilation Errors:** Verify column positions (COBOL is column-sensitive)

---

## Document Information

**Created:** 2026-12-08  
**Version:** 1.0  
**Last Updated:** 2026-12-08  
**Status:** Current  

For questions or updates to this documentation, please review the source COBOL programs in the `/workspaces/12-modernize/src/cobol/` directory.

---

## Sequence Diagram - Data Flow

The following diagram illustrates the complete data flow through the student account management system, showing interactions between the User, Main Program, Operations Module, and Data Storage:

```mermaid
sequenceDiagram
    actor User
    participant MainProgram as main.cob<br/>(MainProgram)
    participant Operations as operations.cob<br/>(Operations)
    participant DataProgram as data.cob<br/>(DataProgram)
    participant Storage as Account<br/>Storage

    User->>MainProgram: Interact with App
    MainProgram->>MainProgram: Display Menu (1-4)
    MainProgram->>User: Show Options
    
    alt User Selects: View Balance (1)
        User->>MainProgram: Enter Choice: 1
        MainProgram->>Operations: CALL 'Operations' USING 'TOTAL '
        Operations->>DataProgram: CALL 'DataProgram'<br/>USING 'READ', FINAL-BALANCE
        DataProgram->>Storage: Retrieve Current Balance
        Storage-->>DataProgram: Return STORAGE-BALANCE
        DataProgram->>DataProgram: MOVE to BALANCE Parameter
        DataProgram-->>Operations: Return Current Balance
        Operations->>Operations: MOVE Balance to DISPLAY Variable
        Operations-->>MainProgram: GOBACK
        MainProgram->>User: Display "Current balance: $X,XXX.XX"
    
    else User Selects: Credit Account (2)
        User->>MainProgram: Enter Choice: 2
        MainProgram->>Operations: CALL 'Operations' USING 'CREDIT'
        Operations->>User: "Enter credit amount: "
        User->>Operations: Amount
        Operations->>Operations: ACCEPT AMOUNT
        Operations->>DataProgram: CALL 'DataProgram'<br/>USING 'READ', FINAL-BALANCE
        DataProgram->>Storage: Retrieve Current Balance
        Storage-->>DataProgram: Return STORAGE-BALANCE
        DataProgram-->>Operations: Return Current Balance
        Operations->>Operations: ADD AMOUNT TO FINAL-BALANCE
        Operations->>DataProgram: CALL 'DataProgram'<br/>USING 'WRITE', FINAL-BALANCE
        DataProgram->>Storage: Update Balance with New Value
        DataProgram-->>Operations: Confirm Write Complete
        Operations-->>MainProgram: GOBACK
        MainProgram->>User: Display "Amount credited.<br/>New balance: $X,XXX.XX"
    
    else User Selects: Debit Account (3)
        User->>MainProgram: Enter Choice: 3
        MainProgram->>Operations: CALL 'Operations' USING 'DEBIT '
        Operations->>User: "Enter debit amount: "
        User->>Operations: Amount
        Operations->>Operations: ACCEPT AMOUNT
        Operations->>DataProgram: CALL 'DataProgram'<br/>USING 'READ', FINAL-BALANCE
        DataProgram->>Storage: Retrieve Current Balance
        Storage-->>DataProgram: Return STORAGE-BALANCE
        DataProgram-->>Operations: Return Current Balance
        Operations->>Operations: Validate: Balance >= Amount?
        
        alt Sufficient Funds (Balance >= Amount)
            Operations->>Operations: SUBTRACT AMOUNT FROM FINAL-BALANCE
            Operations->>DataProgram: CALL 'DataProgram'<br/>USING 'WRITE', FINAL-BALANCE
            DataProgram->>Storage: Update Balance with New Value
            DataProgram-->>Operations: Confirm Write Complete
            Operations-->>MainProgram: GOBACK
            MainProgram->>User: Display "Amount debited.<br/>New balance: $X,XXX.XX"
        
        else Insufficient Funds (Balance < Amount)
            Operations-->>MainProgram: GOBACK
            MainProgram->>User: Display "Insufficient funds<br/>for this debit."
        end
    
    else User Selects: Exit (4)
        User->>MainProgram: Enter Choice: 4
        MainProgram->>MainProgram: MOVE 'NO' TO CONTINUE-FLAG
        MainProgram->>User: "Exiting the program. Goodbye!"
        MainProgram->>MainProgram: STOP RUN
    end
    
    opt Loop Until Exit
        MainProgram->>MainProgram: Loop Back to Menu Display
    end
```

### Sequence Diagram Components

**Actors & Components:**
- **User** - System user interacting with the program
- **main.cob (MainProgram)** - Entry point and user interface orchestrator
- **operations.cob (Operations)** - Business logic processor
- **data.cob (DataProgram)** - Data persistence and storage manager
- **Account Storage** - In-memory balance storage

**Key Data Flow Patterns:**

1. **READ Operation** (Balance Inquiry)
   - Operations → DataProgram: Requests current balance with 'READ' operation
   - DataProgram → Storage: Retrieves STORAGE-BALANCE value
   - DataProgram → Operations: Returns balance via LINKAGE SECTION

2. **WRITE Operation** (Credit/Debit)
   - Operations → DataProgram: Sends calculated balance with 'WRITE' operation
   - DataProgram → Storage: Updates STORAGE-BALANCE with new value
   - DataProgram → Operations: Confirms completion

3. **Validation & Control Flow** (Debit Only)
   - Operations validates balance before debit
   - If valid: Performs calculation and writes new balance
   - If invalid: Returns to MainProgram without writing
   - MainProgram displays appropriate user feedback

4. **Program Control** (CALL/GOBACK)
   - MainProgram uses CALL to invoke Operations with operation type parameter
   - Operations uses CALL to invoke DataProgram with operation type and balance
   - Both use GOBACK to return control to caller
   - Loop continues in MainProgram until user exits

**Data Passed Between Components:**
- Operation Type: 'TOTAL ', 'CREDIT', 'DEBIT ' (6 characters)
- Balance Amount: PIC 9(6)V99 (monetary values in dollars and cents)
- User Input: Amounts and menu choices
