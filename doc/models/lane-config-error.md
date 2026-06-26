
# Lane Config Error

*This model accepts additional fields of type object.*

## Structure

`LaneConfigError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SourceChain` | `string` | Required | Source chain identifier that failed configuration |
| `DestinationChain` | `string` | Required | Destination chain identifier that failed configuration |
| `Reason` | `string` | Required | Human-readable reason for the configuration failure |
| `MissingFields` | `List<string>` | Required | List of missing or invalid configuration fields |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CcipDirectoryAndConfigurationRestApiV1.Standard.Models;
using CcipDirectoryAndConfigurationRestApiV1.Standard.Utilities;
using System.Collections.Generic;

LaneConfigError laneConfigError = new LaneConfigError
{
    SourceChain = "sourceChain8",
    DestinationChain = "destinationChain8",
    Reason = "reason2",
    MissingFields = new List<string>
    {
        "missingFields3",
        "missingFields4",
        "missingFields5",
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

