
# Token Config Error

*This model accepts additional fields of type object.*

## Structure

`TokenConfigError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Symbol` | `string` | Required | Token symbol |
| `Reason` | `string` | Required | Reason for the configuration error |
| `MissingFields` | `List<string>` | Required | List of missing required fields |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CcipDirectoryAndConfigurationRestApiV1.Standard.Models;
using CcipDirectoryAndConfigurationRestApiV1.Standard.Utilities;
using System.Collections.Generic;

TokenConfigError tokenConfigError = new TokenConfigError
{
    Symbol = "symbol0",
    Reason = "reason6",
    MissingFields = new List<string>
    {
        "missingFields9",
        "missingFields0",
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

