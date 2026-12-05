# LedgerAccountsFilterType

Filter by account type. Supported only on a subset of connectors (e.g. QuickBooks, Intuit Enterprise Suite); connectors that do not support it reject `filter[type]` with a `400 UnsupportedFiltersError`. Returns only accounts whose `type` equals the value, so a type the connector never returns yields an empty list.

## Example Usage

```csharp
using ApideckUnifySdk.Models.Components;

var value = LedgerAccountsFilterType.AccountsPayable;

// Open enum: use .Of() to create instances from custom string values
var custom = LedgerAccountsFilterType.Of("custom_value");
```


## Values

| Name                  | Value                 |
| --------------------- | --------------------- |
| `AccountsPayable`     | accounts_payable      |
| `AccountsReceivable`  | accounts_receivable   |
| `Balancesheet`        | balancesheet          |
| `Bank`                | bank                  |
| `CostsOfSales`        | costs_of_sales        |
| `CreditCard`          | credit_card           |
| `CurrentAsset`        | current_asset         |
| `CurrentLiability`    | current_liability     |
| `Equity`              | equity                |
| `Expense`             | expense               |
| `FixedAsset`          | fixed_asset           |
| `NonCurrentAsset`     | non_current_asset     |
| `NonCurrentLiability` | non_current_liability |
| `OtherAsset`          | other_asset           |
| `OtherExpense`        | other_expense         |
| `OtherIncome`         | other_income          |
| `OtherLiability`      | other_liability       |
| `Revenue`             | revenue               |
| `Sales`               | sales                 |
| `Other`               | other                 |