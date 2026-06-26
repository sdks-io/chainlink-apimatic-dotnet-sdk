
# Token Metadata

*This model accepts additional fields of type object.*

## Structure

`TokenMetadata`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Environment` | [`Environment`](../../doc/models/environment.md) | Required | The network environment |
| `Timestamp` | `DateTime` | Required | ISO timestamp of the response |
| `RequestId` | `Guid` | Required | Unique identifier for the request |
| `IgnoredTokenCount` | `int` | Required | Number of tokens ignored due to configuration issues<br><br>**Constraints**: `>= 0` |
| `ValidTokenCount` | `int` | Required | Number of valid tokens in the response<br><br>**Constraints**: `>= 0` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CcipDirectoryAndConfigurationRestApiV1.Standard.Models;
using CcipDirectoryAndConfigurationRestApiV1.Standard.Utilities;
using System.Globalization;

TokenMetadata tokenMetadata = new TokenMetadata
{
    Environment = Environment.Mainnet,
    Timestamp = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    RequestId = new Guid("000022de-0000-0000-0000-000000000000"),
    IgnoredTokenCount = 130,
    ValidTokenCount = 202,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

