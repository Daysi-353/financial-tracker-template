# 📊 Spreadsheet Template Structures

## How to Build Your Financial Tracker in Google Sheets or Excel

This guide provides the exact structure and formulas you need to create each sheet.

---

## SHEET 1: DASHBOARD

### Layout Structure

```
┌─────────────────────────────────────────┐
│  FINANCIAL DASHBOARD - [MONTH/YEAR]    │
├─────────────────────────────────────────┤
│                                         │
│  Key Metrics (Top Row)                 │
│  ┌──────────┬──────────┬──────────┐    │
│  │ Income   │ Expenses │ Net      │    │
│  │ $5,000   │ $2,500   │ $2,500   │    │
│  └──────────┴──────────┴──────────┘    │
│                                         │
│  Budget Status                         │
│  ┌──────────┬──────────┐               │
│  │ Budgeted │ 75% Used │               │
│  │ $2,500   │ [=====>  │               │
│  └──────────┴──────────┘               │
│                                         │
│  Quick Charts (Right Side)             │
│  • Expense Pie Chart                   │
│  • Monthly Comparison                  │
│  • Goals Progress                      │
│                                         │
│  Recent Transactions                   │
│  [List of last 10 transactions]        │
│                                         │
└─────────────────────────────────────────┘
```

### Key Metrics Section
| Metric | Formula | Example |
|--------|---------|---------|
| **Total Income** | =SUM(Income!B:B) | $5,000 |
| **Total Expenses** | =SUM(Expenses!B:B) | $2,500 |
| **Net Income** | =Total Income - Total Expenses | $2,500 |
| **Savings Rate %** | =(Net Income / Total Income) * 100 | 50% |
| **Budget Used %** | =(Total Expenses / Budget Amount) * 100 | 75% |

---

## SHEET 2: INCOME TRACKER

### Column Headers
| A | B | C | D | E | F |
|---|---|---|---|---|---|
| Date | Source | Description | Amount | Payment Method | Notes |

### Sample Data
```
2024-01-15 | Salary | Monthly salary | $4,000 | Direct Deposit | Regular
2024-01-18 | Freelance | Web project | $500 | Bank Transfer | Completed
2024-01-22 | Bonus | Year-end bonus | $1,000 | Check | One-time
```

### Calculations
- **Monthly Total:** =SUM(D:D)
- **Total by Source:** Use SUMIF function
  - Example: =SUMIF(B:B,"Salary",D:D)
- **Average Transaction:** =AVERAGE(D:D)

### Formatting
- Date column: Format as dates (MM/DD/YYYY)
- Amount column: Format as currency
- Freeze first row for easy scrolling

---

## SHEET 3: EXPENSE TRACKER

### Column Headers
| A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|
| Date | Category | Description | Amount | Payment Method | Account | Notes |

### Category Dropdown (Data Validation)
Create a list in Settings sheet and use data validation:
1. Select column C
2. Data → Data Validation
3. Choose "List from a range"
4. Reference: Settings!A:A

### Sample Data
```
2024-01-02 | Groceries | Whole Foods | $65.32 | Debit Card | Checking | Weekly shopping
2024-01-03 | Dining Out | Coffee | $5.50 | Credit Card | Chase | Daily coffee
2024-01-05 | Gas | Shell | $45.00 | Credit Card | Chase | Fill up
```

### Calculations
- **Total Expenses:** =SUM(D:D)
- **By Category:** =SUMIF(B:B,"Groceries",D:D)
- **By Payment Method:** =SUMIF(F:F,"Debit Card",D:D)

### Conditional Formatting (Optional)
- High amounts: Red background ($100+)
- Medium amounts: Yellow background ($50-$100)
- Small amounts: Green background (<$50)

---

## SHEET 4: BUDGET PLANNER

### Structure
| A | B | C | D | E |
|---|---|---|---|---|
| Category | Budgeted | Actual | Remaining | % Used |

### Sample Data
```
Groceries | $400 | $312 | $88 | 78%
Dining Out | $100 | $75 | $25 | 75%
Transportation | $300 | $280 | $20 | 93%
Utilities | $200 | $185 | $15 | 92%
Entertainment | $150 | $120 | $30 | 80%
```

### Formulas
```
Column B (Budgeted): Enter your planned amount
Column C (Actual): =SUMIF(Expenses!B:B,[Category],Expenses!D:D)
Column D (Remaining): =B-C
Column E (% Used): =(C/B)*100
```

### Conditional Formatting
- Green (0-70% used): On budget
- Yellow (70-100% used): Approaching limit
- Red (>100% used): Over budget

### Total Row
- Total Budgeted: =SUM(B:B)
- Total Actual: =SUM(C:C)
- Total Remaining: =SUM(D:D)

---

## SHEET 5: GOALS TRACKER

### Structure
| A | B | C | D | E | F |
|---|---|---|---|---|---|
| Goal Name | Target Amount | Current Saved | Remaining | % Complete | Target Date |

### Sample Data
```
Emergency Fund | $5,000 | $2,500 | $2,500 | 50% | 2024-06-30
Vacation | $3,000 | $1,200 | $1,800 | 40% | 2024-08-15
Car Down Payment | $10,000 | $4,500 | $5,500 | 45% | 2024-12-31
```

### Formulas
```
Column C (Current Saved): Enter or reference from Goals sheet
Column D (Remaining): =B-C
Column E (% Complete): =(C/B)*100
```

### Progress Visualization
Use a bar chart or progress bars to show:
- How much saved
- How much remaining
- Target date approaching

### Charts
Create a horizontal bar chart showing progress toward each goal

---

## SHEET 6: MONTHLY REPORT

### Report Header
```
═══════════════════════════════════════
    FINANCIAL REPORT - JANUARY 2024
═══════════════════════════════════════
```

### Income Section
```
INCOME SUMMARY
─────────────────────
Salary             $4,000
Freelance          $  500
Bonus              $1,000
─────────────────────
TOTAL INCOME       $5,500
```

### Expense Section
```
EXPENSE SUMMARY
─────────────────────
Groceries          $  312
Dining Out         $   75
Gas                $  285
Utilities          $  185
Entertainment      $  120
─────────────────────
TOTAL EXPENSES     $  977
```

### Summary Section
```
FINANCIAL SUMMARY
─────────────────────
Total Income       $5,500
Total Expenses     $  977
Net Income         $4,523
Savings Rate       82%
─────────────────────
```

### Formulas
```
Income Total: =SUM(Income!B:B)
Expense Total: =SUM(Expenses!B:B)
Net: =Income Total - Expense Total
Savings Rate: =(Net / Income Total) * 100
```

---

## SHEET 7: SETTINGS/CATEGORIES

### Master Category List
```
A: Categories
───────────────
Groceries
Dining Out
Gas
Utilities
Entertainment
Shopping
Healthcare
Personal Care
Insurance
Subscriptions
Other
```

### Account List
```
B: Accounts
───────────────
Checking
Savings
Credit Card - Chase
Credit Card - Amex
Business Account
```

### Payment Methods
```
C: Payment Methods
───────────────
Cash
Debit Card
Credit Card
Check
Transfer
Other
```

### This sheet is used for data validation dropdowns throughout the tracker

---

## SHEET 8: TAX DEDUCTION TRACKER (Optional)

### Structure
| A | B | C | D | E | F |
|---|---|---|---|---|---|
| Date | Category | Description | Amount | Receipt | Tax Year |

### Sample Data
```
2024-01-15 | Office Supplies | Pens & paper | $25.50 | Receipt 001 | 2024
2024-01-20 | Equipment | Monitor | $299.00 | Receipt 002 | 2024
2024-02-10 | Vehicle | Gas (business) | $45.00 | Receipt 003 | 2024
```

### Calculations
- **Total Deductions:** =SUM(E:E)
- **By Category:** =SUMIF(B:B,[Category],E:E)
- **Tax Year Summary:** =SUMIF(F:F,2024,E:E)

---

## SHEET 9: INVESTMENT TRACKER (Optional)

### Structure
| A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|
| Investment | Type | Shares | Cost/Share | Current Price | Current Value | Gain/Loss % |

### Sample Data
```
Apple Stock | Stock | 10 | $150 | $175 | $1,750 | 16.7%
Vanguard Fund | Fund | 50 | $100 | $112 | $5,600 | 12%
Bitcoin | Crypto | 0.5 | $40,000 | $42,000 | $21,000 | 5%
```

### Formulas
```
Column E (Current Value): =C*F
Column G (Gain/Loss %): =((F-D)/D)*100
```

---

## CHART EXAMPLES

### Pie Chart: Expense Breakdown
- Data: Categories + Amounts from Budget sheet
- Shows what percentage of budget each category uses

### Bar Chart: Monthly Comparison
- X-axis: Months
- Y-axis: Total expenses
- Shows spending trends over time

### Progress Chart: Goals
- Horizontal bar for each goal
- Shows % complete

### Line Chart: Spending Trends
- X-axis: Dates
- Y-axis: Cumulative spending
- Shows if spending is increasing/decreasing

---

## FORMULAS QUICK REFERENCE

```
SUM: =SUM(A1:A10)
SUMIF: =SUMIF(Range, Criteria, Sum_Range)
AVERAGE: =AVERAGE(A1:A10)
COUNT: =COUNT(A1:A10)
IF: =IF(Condition, True_Value, False_Value)
TODAY: =TODAY()
```

---

## COLOR SCHEME SUGGESTIONS

- **Income:** Green (#4CAF50)
- **Expenses:** Red (#F44336)
- **Savings:** Blue (#2196F3)
- **Budget Used:** Yellow (#FFC107)
- **Over Budget:** Dark Red (#D32F2F)
- **Headers:** Dark Gray (#424242)

---

## NEXT STEPS

1. Create sheets in this order
2. Set up data validation for dropdowns
3. Enter your data
4. Add formulas as shown
5. Create charts
6. Format with colors
7. Test all calculations
8. Make your first copy/backup

**Ready to build? Let's go! 📊**
