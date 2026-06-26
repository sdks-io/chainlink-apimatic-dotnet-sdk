
# On Ramp

*This model accepts additional fields of type object.*

## Structure

`OnRamp`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Address` | `string` | Required | OnRamp contract address |
| `Version` | `string` | Required | Normalized semantic version of the OnRamp contract<br><br>**Constraints**: *Pattern*: `^\d+\.\d+\.\d+$` |
| `EnforceOutOfOrder` | `bool?` | Optional | Whether the OnRamp enforces out-of-order execution |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CcipDirectoryAndConfigurationRestApiV1.Standard.Models;
using CcipDirectoryAndConfigurationRestApiV1.Standard.Utilities;

OnRamp onRamp = new OnRamp
{
    Address = "address0",
    Version = "version0",
    EnforceOutOfOrder = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

