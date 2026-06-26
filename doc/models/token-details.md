
# Token Details

*This model accepts additional fields of type object.*

## Structure

`TokenDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Symbol` | `string` | Required | Token symbol identifier |
| `Lanes` | `object` | Required | Available token lanes: source chain to array of destination chains |
| `Chains` | [`List<TokenChainInfo>`](../../doc/models/token-chain-info.md) | Required | Detailed information about the token on each chain |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CcipDirectoryAndConfigurationRestApiV1.Standard.Models;
using CcipDirectoryAndConfigurationRestApiV1.Standard.Models.Containers;
using CcipDirectoryAndConfigurationRestApiV1.Standard.Utilities;
using System.Collections.Generic;

TokenDetails tokenDetails = new TokenDetails
{
    Symbol = "symbol6",
    Lanes = new Dictionary<string, object>
    {
        ["key0"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        ["key1"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Chains = new List<TokenChainInfo>
    {
        new TokenChainInfo
        {
            ChainId = TokenChainInfoChainId.FromNumber(246),
            ChainName = "chainName0",
            TokenAddress = "tokenAddress0",
            Decimals = 18,
            PoolType = PoolType.LockRelease,
            PoolAddress = "poolAddress8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

