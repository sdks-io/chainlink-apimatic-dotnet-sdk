
# Token Chain Info

*This model accepts additional fields of type object.*

## Structure

`TokenChainInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ChainId` | [`TokenChainInfoChainId`](../../doc/models/containers/token-chain-info-chain-id.md) | Required | This is a container for one-of cases. |
| `ChainName` | `string` | Required | Human-readable name of the chain |
| `TokenAddress` | `string` | Required | Token contract address on this chain |
| `Decimals` | `int` | Required | Number of decimals used for the token<br><br>**Constraints**: `>= 0`, `<= 18` |
| `PoolType` | [`PoolType`](../../doc/models/pool-type.md) | Required | Type of pool for this token |
| `PoolAddress` | `string` | Required | Token pool contract address (if applicable) |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CcipDirectoryAndConfigurationRestApiV1.Standard.Models;
using CcipDirectoryAndConfigurationRestApiV1.Standard.Models.Containers;
using CcipDirectoryAndConfigurationRestApiV1.Standard.Utilities;

TokenChainInfo tokenChainInfo = new TokenChainInfo
{
    ChainId = TokenChainInfoChainId.FromNumber(112),
    ChainName = "chainName8",
    TokenAddress = "tokenAddress2",
    Decimals = 18,
    PoolType = PoolType.Usdc,
    PoolAddress = "poolAddress6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

