# TimeEntriesSortBy

The field on which to sort the Time Entries

## Example Usage

```csharp
using ApideckUnifySdk.Models.Components;

var value = TimeEntriesSortBy.TransactionDate;

// Open enum: use .Of() to create instances from custom string values
var custom = TimeEntriesSortBy.Of("custom_value");
```


## Values

| Name              | Value             |
| ----------------- | ----------------- |
| `TransactionDate` | transaction_date  |
| `UpdatedAt`       | updated_at        |
| `CreatedAt`       | created_at        |