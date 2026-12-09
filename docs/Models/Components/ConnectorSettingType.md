# ConnectorSettingType

The type of the setting. `copy` displays a server-derived value with a copy affordance and `info` displays guidance only. Neither accepts input.

## Example Usage

```csharp
using ApideckUnifySdk.Models.Components;

var value = ConnectorSettingType.Text;
```


## Values

| Name             | Value            |
| ---------------- | ---------------- |
| `Text`           | text             |
| `Checkbox`       | checkbox         |
| `Tel`            | tel              |
| `Email`          | email            |
| `Url`            | url              |
| `Textarea`       | textarea         |
| `Select`         | select           |
| `FilteredSelect` | filtered-select  |
| `MultiSelect`    | multi-select     |
| `Datetime`       | datetime         |
| `Date`           | date             |
| `Time`           | time             |
| `Number`         | number           |
| `Password`       | password         |
| `Copy`           | copy             |
| `Info`           | info             |