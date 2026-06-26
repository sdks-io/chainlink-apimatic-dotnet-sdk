
# Lane Details

*This model accepts additional fields of type object.*

## Structure

`LaneDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SourceChain` | [`ChainInfo`](../../doc/models/chain-info.md) | Required | Chain information used in lane endpoints. Note: chainType and chainFamily are intentionally excluded from this schema for API responses. |
| `DestinationChain` | [`ChainInfo`](../../doc/models/chain-info.md) | Required | Chain information used in lane endpoints. Note: chainType and chainFamily are intentionally excluded from this schema for API responses. |
| `OnRamp` | [`OnRamp`](../../doc/models/on-ramp.md) | Required | - |
| `OffRamp` | [`OffRamp`](../../doc/models/off-ramp.md) | Required | - |
| `SupportedTokens` | `List<string>` | Required | List of supported token keys (e.g., LINK, CCIP-BnM, USDC) |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CcipDirectoryAndConfigurationRestApiV1.Standard.Models;
using CcipDirectoryAndConfigurationRestApiV1.Standard.Models.Containers;
using CcipDirectoryAndConfigurationRestApiV1.Standard.Utilities;
using System.Collections.Generic;

LaneDetails laneDetails = new LaneDetails
{
    SourceChain = new ChainInfo
    {
        ChainId = ChainInfoChainId.FromNumber(214),
        DisplayName = "displayName6",
        Selector = "selector8",
        InternalId = "internalId0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    DestinationChain = new ChainInfo
    {
        ChainId = ChainInfoChainId.FromNumber(250),
        DisplayName = "displayName6",
        Selector = "selector8",
        InternalId = "internalId0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    OnRamp = new OnRamp
    {
        Address = "address0",
        Version = "version0",
        EnforceOutOfOrder = false,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    OffRamp = new OffRamp
    {
        Address = "address2",
        Version = "version2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    SupportedTokens = new List<string>
    {
        "supportedTokens7",
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

