# StockReorder: low-stock reorder robot

A State Machine robot that reads Delta Trading's stock list, keeps the products that are running low, works out what to order, and flags the big orders for the manager.

## The big picture

```
 ┌──────┐  Stock read      ┌──────────┐  Product left     ┌─────────┐
 │ Init │ ───────────────▶ │ Get Next │ ────────────────▶ │ Process │
 └──────┘                  └──────────┘ ◀──────────────── └─────────┘
    │ Stock file missing        │ No product left    Product done
    ▼                           ▼
 ┌──────────────────────────────────────────┐
 │ End (final): save ReorderList + summary  │
 └──────────────────────────────────────────┘
```

| State | What its Entry does | Leaves by |
| --- | --- | --- |
| **Init** | Reads `Data\Stock.xlsx` (sheet Stock). Keeps the low products with LINQ. Adds the OrderQty, Cost and Status columns. Sets `rowIndex = 0`. If the file can't be read, logs one Error line and sets `stockRead = False`. | `stockRead` → Get Next · `Not stockRead` → End |
| **Get Next** | `hasProduct = rowIndex < dtLow.Rows.Count` | `hasProduct` → Process · `Not hasProduct` → End |
| **Process** | Takes row `rowIndex`, invokes **CalculateReorder.xaml**, writes the 3 results into the row, then `rowIndex + 1` | always → Get Next |
| **End** *(final)* | Writes `Data\Output\ReorderList.xlsx` and logs the LINQ summary line (or "ended early" if the file was missing) | — |

**Why a State Machine and not a For Each?** A For Each runs top to bottom once. A State Machine moves between states and picks the arrow whose condition is True, which is the same skeleton as REFramework (Init → Get Transaction Data → Process → End). The `rowIndex` counter does the For Each's job by hand. If you forget `rowIndex + 1`, the robot processes the same product forever.

## The rule: CalculateReorder.xaml

Arguments: `in_Qty` (Int32), `in_ReorderLevel` (Int32), `in_UnitCost` (Decimal) → `out_OrderQty` (Int32), `out_Cost` (Decimal), `out_Status` (String).

```
OrderQty = ReorderLevel × 2 − Qty
Cost     = OrderQty × UnitCost
Status   = "Needs approval" if Cost > 10,000, otherwise "Ordered"
```

It is only called for **low** products: the "is it low?" question is answered once, by the LINQ filter in Init.

**The LINQ filter (Init):**

```vb
dtStock.AsEnumerable().Where(Function(r) CInt(r("Qty")) <= CInt(r("ReorderLevel"))).CopyToDataTable()
```

`<=` (not `<`) is what keeps **P-05** (Qty 10, ReorderLevel 10): "at or below". The full expression is wrapped in `If(...Any(...), ..., dtStock.Clone())` because `CopyToDataTable` crashes on an empty result.

## Expected results (checked against Stock.xlsx)

```
Products read: 15 · Low products: 8
P-01  order 32  cost  8,000.00  Ordered
P-03  order  8  cost 39,000.00  Needs approval
P-05  order 10  cost  5,000.00  Ordered          ← exactly at its reorder level
P-07  order 27  cost 11,475.00  Needs approval
P-08  order  5  cost 36,750.00  Needs approval
P-11  order  8  cost 49,600.00  Needs approval
P-12  order 15  cost 17,250.00  Needs approval
P-15  order 45  cost  1,575.00  Ordered
8 low products - Ordered total 14,575.00 EGP - 5 need approval
```

## Still to do in Studio (needs your PC and accounts)

1. **Open** the folder in Studio and let it restore the packages (Excel, System, Testing). If a version is missing, install the latest stable one.
2. **Run Main** and compare the Output panel with the results above. Take the screenshot **OutputPanel_<YourName>.png**.
3. **Missing-file check:** rename `Data\Stock.xlsx`, run, and confirm the robot reaches End with one Error line. Then rename it back.
4. **Test case:** right-click `CalculateReorder.xaml` › Create Test Case › BDD, Test Data = **File** › `Tests\ReorderTestData_Adham.xlsx`, sheet **TestData**.
   - When: `in_Qty = CInt(Qty)`, `in_ReorderLevel = CInt(ReorderLevel)`, `in_UnitCost = CDec(UnitCost)`, outs → `orderQty`, `cost`, `status`
   - Then: two **Verify Expression With Operator**: `cost = CDec(ExpectedCost)` and `status = ExpectedStatus.ToString`
   - Run it in Test Explorer: **6 rows, all Passed**. Take **TestExplorer_<YourName>.png**.
   - Break check: change `10000` to `9000` in CalculateReorder, so the 10,000 row fails. Then put it back.
5. **Git:** status bar › Add To Source Control › Git Init › commit › add your **public** GitHub repo as remote › Commit and Push. Put the repo link in **GitHub.txt**.
6. **Zip** as `StockReorder_<YourName>.zip`: this project folder, `ReorderList_<YourName>.xlsx` (copy of `Data\Output\ReorderList.xlsx`), `ReorderTestData_<YourName>.xlsx`, `GitHub.txt` and the two screenshots.

## The test rows (Tests\ReorderTestData_Adham.xlsx)

| Qty | ReorderLevel | UnitCost | Expected OrderQty | Expected Cost | Expected Status | Why this row |
| --- | --- | --- | --- | --- | --- | --- |
| 10 | 10 | 500 | 10 | 5,000 | Ordered | Exactly **at** its reorder level |
| 10 | 10 | 1,000 | 10 | 10,000 | Ordered | Cost **exactly 10,000**: not "more than" |
| 10 | 10 | 1,000.01 | 10 | 10,000.10 | Needs approval | **Just over** 10,000 |
| 8 | 20 | 250 | 32 | 8,000 | Ordered | Normal Ordered (P-01) |
| 2 | 5 | 4,875 | 8 | 39,000 | Needs approval | Normal Needs approval (P-03) |
| 0 | 4 | 6,200 | 8 | 49,600 | Needs approval | Empty shelf (P-11) |
