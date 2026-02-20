# Plan: Add Combobox to Switch Between In-bound and General Data

## Context
User wants to add a combobox to `WeighingTransactionReportFrame` to allow switching between displaying data from:
- **In-bound** (weighing_transactions table) - current functionality
- **General** (weighing_general table) - new functionality

Both tables have the same structure. The `WeighingGeneral` model and `WeighingGeneralMapper` already exist.

## Files to Modify

### 1. WeighingGeneralMapper.java
**Path:** `src/main/java/com/mkl/wbs/mapper/WeighingGeneralMapper.java`

**Changes:**
- Add new method `findCompletedTransactionsWithFilters()` with the same signature and SQL logic as `WeighingTransactionMapper.findCompletedTransactionsWithFilters()`
- This method will query `weighing_general` table instead of `weighing_transactions`

### 2. WeighingTransactionReportFrame.java
**Path:** `src/main/java/com/mkl/wbs/ui/child/WeighingTransactionReportFrame.java`

**Changes:**
- Add new JComboBox `dataSourceComboBox` with options: "In-bound", "General"
- Add import for `WeighingGeneralMapper` and `WeighingGeneral`
- Add new instance variable to track current data source selection
- Modify `initComponents()` to add the combobox in the filter panel
- Modify `loadTransactions()` to:
  - Check the selected data source
  - Use `WeighingTransactionMapper` for "In-bound"
  - Use `WeighingGeneralMapper` for "General"
  - Convert `WeighingGeneral` results to table rows
- Add ActionListener to combobox to trigger data reload when selection changes

## Implementation Details

### WeighingGeneralMapper - New Method
```java
@Select({
    "<script>",
    "SELECT * FROM weighing_general WHERE status = 'COMPLETED' ",
    "<if test='startDate != null'>",
    "  AND second_weighing_time &gt;= #{startDate}",
    "</if>",
    "<if test='endDate != null'>",
    "  AND second_weighing_time &lt;= #{endDate}",
    "</if>",
    // ... same filter conditions as WeighingTransactionMapper
    "ORDER BY second_weighing_time DESC, id ASC",
    "</script>"
})
List<WeighingGeneral> findCompletedTransactionsWithFilters(...);
```

### WeighingTransactionReportFrame - UI Changes
- Add combobox after or before the Product combobox in filter panel
- Options: "In-bound" (default), "General"
- When selection changes, reload data with `searchTransactions()`

### WeighingTransactionReportFrame - Data Loading Changes
- In `loadTransactions()`:
  - If "In-bound" selected: use existing `WeighingTransactionMapper`
  - If "General" selected: use `WeighingGeneralMapper`
  - The table structure remains the same since both tables have identical columns

## Verification
1. Build and run the application
2. Open the WeighingTransactionReportFrame
3. Verify the new "Data Source" combobox is visible with "In-bound" as default
4. Verify default data loads from weighing_transactions table
5. Switch to "General" and verify data loads from weighing_general table
6. Test with various filter combinations (date range, contract, supplier, product)
7. Verify export to Excel still works for both data sources
