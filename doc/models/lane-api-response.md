
# Lane Api Response

*This model accepts additional fields of type object.*

## Structure

`LaneApiResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Metadata` | [`LaneMetadata`](../../doc/models/lane-metadata.md) | Required | - |
| `Data` | [`Dictionary<string, LaneDetails>`](../../doc/models/lane-details.md) | Required | Lane data organized by dynamic lane keys (e.g., '1_to_56', 'ethereum-mainnet_to_polygon-mainnet') |
| `Ignored` | [`List<LaneConfigError>`](../../doc/models/lane-config-error.md) | Required | List of lanes that could not be configured |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CcipDirectoryAndConfigurationRestApiV1.Standard.Models;
using CcipDirectoryAndConfigurationRestApiV1.Standard.Models.Containers;
using CcipDirectoryAndConfigurationRestApiV1.Standard.Utilities;
using System.Collections.Generic;
using System.Globalization;

LaneApiResponse laneApiResponse = new LaneApiResponse
{
    Metadata = new LaneMetadata
    {
        Environment = Environment.Mainnet,
        Timestamp = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
            provider: CultureInfo.InvariantCulture,
            DateTimeStyles.RoundtripKind),
        RequestId = new Guid("000009f4-0000-0000-0000-000000000000"),
        IgnoredLaneCount = 186,
        ValidLaneCount = 156,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Data = new Dictionary<string, LaneDetails>
    {
        ["key0"] = new LaneDetails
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
                "supportedTokens1",
                "supportedTokens0",
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["key1"] = new LaneDetails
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
                "supportedTokens1",
                "supportedTokens0",
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["key2"] = new LaneDetails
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
                "supportedTokens1",
                "supportedTokens0",
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    Ignored = new List<LaneConfigError>
    {
        new LaneConfigError
        {
            SourceChain = "sourceChain4",
            DestinationChain = "destinationChain4",
            Reason = "reason6",
            MissingFields = new List<string>
            {
                "missingFields9",
                "missingFields0",
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

