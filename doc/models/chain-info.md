
# Chain Info

Chain information used in lane endpoints. Note: chainType and chainFamily are intentionally excluded from this schema for API responses.

*This model accepts additional fields of type object.*

## Structure

`ChainInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ChainId` | [`ChainInfoChainId`](../../doc/models/containers/chain-info-chain-id.md) | Required | This is a container for one-of cases. |
| `DisplayName` | `string` | Required | Human-readable name of the chain |
| `Selector` | `string` | Required | CCIP chain selector as a string |
| `InternalId` | `string` | Required | Internal identifier used in configuration |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CcipDirectoryAndConfigurationRestApiV1.Standard.Models;
using CcipDirectoryAndConfigurationRestApiV1.Standard.Models.Containers;
using CcipDirectoryAndConfigurationRestApiV1.Standard.Utilities;

ChainInfo chainInfo = new ChainInfo
{
    ChainId = ChainInfoChainId.FromNumber(210),
    DisplayName = "displayName0",
    Selector = "selector4",
    InternalId = "internalId6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

