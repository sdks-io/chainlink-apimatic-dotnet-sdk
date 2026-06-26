
# Chain Config Error

*This model accepts additional fields of type object.*

## Structure

`ChainConfigError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ChainId` | `int` | Required | Chain ID of the failed configuration |
| `NetworkId` | `string` | Required | Network identifier of the failed configuration |
| `Reason` | `string` | Required | Reason for the configuration failure |
| `MissingFields` | `List<string>` | Required | List of missing required fields |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CcipDirectoryAndConfigurationRestApiV1.Standard.Models;
using CcipDirectoryAndConfigurationRestApiV1.Standard.Utilities;
using System.Collections.Generic;

ChainConfigError chainConfigError = new ChainConfigError
{
    ChainId = 86,
    NetworkId = "networkId4",
    Reason = "reason4",
    MissingFields = new List<string>
    {
        "missingFields1",
        "missingFields2",
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

