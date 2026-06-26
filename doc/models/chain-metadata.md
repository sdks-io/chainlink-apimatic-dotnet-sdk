
# Chain Metadata

*This model accepts additional fields of type object.*

## Structure

`ChainMetadata`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Environment` | [`Environment`](../../doc/models/environment.md) | Required | The network environment |
| `Timestamp` | `DateTime` | Required | ISO timestamp of the response |
| `RequestId` | `Guid` | Required | Unique identifier for the request |
| `IgnoredChainCount` | `int` | Required | Number of chains ignored due to configuration issues<br><br>**Constraints**: `>= 0` |
| `ValidChainCount` | `int` | Required | Number of valid chains in the response<br><br>**Constraints**: `>= 0` |
| `SearchQuery` | `string` | Optional | The search query that was used (only present when search parameter was provided) |
| `SearchType` | [`SearchType?`](../../doc/models/search-type.md) | Optional | The detected type of search query. 'selector' for CCIP selectors (>17 digits), 'chainId' for chain IDs (≤17 digits or Solana base58), 'internalId' for kebab-case identifiers, 'displayName' for fuzzy text search. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CcipDirectoryAndConfigurationRestApiV1.Standard.Models;
using CcipDirectoryAndConfigurationRestApiV1.Standard.Utilities;
using System.Globalization;

ChainMetadata chainMetadata = new ChainMetadata
{
    Environment = Environment.Mainnet,
    Timestamp = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    RequestId = new Guid("0000086e-0000-0000-0000-000000000000"),
    IgnoredChainCount = 0,
    ValidChainCount = 14,
    SearchQuery = "searchQuery4",
    SearchType = SearchType.InternalId,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

