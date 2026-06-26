
# Token Api Response

*This model accepts additional fields of type object.*

## Structure

`TokenApiResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Metadata` | [`TokenMetadata`](../../doc/models/token-metadata.md) | Required | - |
| `Data` | [`Dictionary<string, TokenChainData>`](../../doc/models/token-chain-data.md) | Required | Token data indexed by token symbol and then by chain ID/selector |
| `Ignored` | [`List<TokenConfigError>`](../../doc/models/token-config-error.md) | Required | List of tokens that were ignored due to configuration issues |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CcipDirectoryAndConfigurationRestApiV1.Standard.Models;
using CcipDirectoryAndConfigurationRestApiV1.Standard.Models.Containers;
using CcipDirectoryAndConfigurationRestApiV1.Standard.Utilities;
using System.Collections.Generic;
using System.Globalization;

TokenApiResponse tokenApiResponse = new TokenApiResponse
{
    Metadata = new TokenMetadata
    {
        Environment = Environment.Mainnet,
        Timestamp = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
            provider: CultureInfo.InvariantCulture,
            DateTimeStyles.RoundtripKind),
        RequestId = new Guid("000009f4-0000-0000-0000-000000000000"),
        IgnoredTokenCount = 212,
        ValidTokenCount = 32,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Data = new Dictionary<string, TokenChainData>
    {
        ["key0"] = new TokenChainData
        {
            ChainId = TokenChainDataChainId.FromNumber(242),
            ChainName = "chainName4",
            TokenAddress = "tokenAddress4",
            Decimals = 16,
            PoolType = PoolType.LockRelease,
            PoolAddress = "poolAddress2",
            Name = "name0",
            Symbol = "symbol2",
            Destinations = new List<string>
            {
                "destinations8",
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["key1"] = new TokenChainData
        {
            ChainId = TokenChainDataChainId.FromNumber(242),
            ChainName = "chainName4",
            TokenAddress = "tokenAddress4",
            Decimals = 16,
            PoolType = PoolType.LockRelease,
            PoolAddress = "poolAddress2",
            Name = "name0",
            Symbol = "symbol2",
            Destinations = new List<string>
            {
                "destinations8",
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    Ignored = new List<TokenConfigError>
    {
        new TokenConfigError
        {
            Symbol = "symbol0",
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

