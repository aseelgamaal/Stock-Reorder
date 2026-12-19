# Low-Stock Reorder Automation (UiPath State Machine)

A UiPath Studio robot that reads the warehouse stock list, finds products at or below their reorder level using LINQ, works out the order quantity, cost and approval status for each, and proves the rule with a data-driven test case.

## How it works

| State | What it does |
|---|---|
| **Init - Read & Filter Stock** | Reads `Data/Stock.xlsx` (sheet `Stock`) and keeps rows where `Qty <= ReorderLevel` with LINQ. If the file cannot be read, the error is caught and logged once, and the robot moves to the final state. |
| **Get Next Product** | Picks the next low product. Goes to Process Product while `int_Index < Rows.Count`, otherwise to the final state. |
| **Process Product** | Invokes `CalculateReorder.xaml`, writes the results into the row, and increments the index. |
| **Final State** | Writes `Data/Output/ReorderList.xlsx` and logs a LINQ summary. If the run ended early (error or no low products), it logs that and writes nothing. |

### Reorder rule (`CalculateReorder.xaml`)
- Order Qty = `ReorderLevel × 2 − Qty`
- Cost = `Order Qty × UnitCost`
- Status = `Needs approval` if `Cost > 10,000`, otherwise `Ordered`

### Expected result
`8 low products · Ordered total 14,575.00 EGP · 5 need approval.`

## Project structure

```text
StockReorder_Aseel/
├── Main.xaml                  # State Machine (entry point)
├── CalculateReorder.xaml      # Reorder rule: Order Qty, Cost, Status
├── TestData_Workflow.xaml     # Data-driven test case (6 rows)
├── project.json               # Project manifest and dependencies
├── project.uiproj
├── entry-points.json
├── .variations/
│   └── ReorderTestData_Aseel_TestData.json   # Test data binding
├── Data/
│   ├── Stock.xlsx                      # Input: 15 products
│   ├── ReorderTestData.xlsx      # Test rows with expected output
│   └── Output/
│       └── ReorderList.xlsx            # Output: 8 low products
└── README.md
```

## Testing
`TestData_Workflow.xaml` runs the reorder rule against `Data/ReorderTestData_Aseel.xlsx` (6 rows) and verifies Order Qty, Cost and Status:
- Sample from the brief (P-01): 32, 8,000, Ordered
- Exactly at the reorder level
- Cost exactly 10,000 → Ordered
- Cost just over 10,000 (10,001) → Needs approval
- A normal Ordered case and a normal Needs approval case

## How to run
1. Open the project in UiPath Studio (2025.10 or later).
2. Restore `UiPath.Excel.Activities` and `UiPath.Testing.Activities` in Manage Packages.
3. Make sure `Data/Stock.xlsx` exists.
4. Run `Main.xaml` to produce `Data/Output/ReorderList.xlsx`, or run `TestData_Workflow.xaml` from the Test Explorer.
