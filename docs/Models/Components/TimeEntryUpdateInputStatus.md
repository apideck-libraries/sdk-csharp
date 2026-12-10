# TimeEntryUpdateInputStatus

Approval and posting status of the time entry, for systems with a time approval flow. `posted` means the accounting system has posted the time to its ledger or journals. Approved and posted time usually can no longer be changed. Most systems set the status through their own approval flow; whether it can be written depends on the connector.

## Example Usage

```csharp
using ApideckUnifySdk.Models.Components;

var value = TimeEntryUpdateInputStatus.Draft;

// Open enum: use .Of() to create instances from custom string values
var custom = TimeEntryUpdateInputStatus.Of("custom_value");
```


## Values

| Name              | Value             |
| ----------------- | ----------------- |
| `Draft`           | draft             |
| `PendingApproval` | pending_approval  |
| `Approved`        | approved          |
| `Rejected`        | rejected          |
| `Posted`          | posted            |
| `Other`           | other             |