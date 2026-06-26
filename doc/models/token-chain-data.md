
# Token Chain Data

*This model accepts additional fields of type object.*

## Structure

`TokenChainData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ChainId` | [`TokenChainDataChainId`](../../doc/models/containers/token-chain-data-chain-id.md) | Required | This is a container for one-of cases. |
| `ChainName` | `string` | Required | Human-readable name of the chain |
| `TokenAddress` | `string` | Required | Token contract address on this chain |
| `Decimals` | `int` | Required | Number of decimals used for the token<br><br>**Constraints**: `>= 0`, `<= 18` |
| `PoolType` | [`PoolType`](../../doc/models/pool-type.md) | Required | Type of pool for this token |
| `PoolAddress` | `string` | Required | Token pool contract address (if applicable) |
| `Name` | `string` | Optional | Name of the token |
| `Symbol` | `string` | Optional | Symbol of the token |
| `Destinations` | `List<string>` | Optional | Destination chains this token can be sent to |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CcipDirectoryAndConfigurationRestApiV1.Standard.Models;
using CcipDirectoryAndConfigurationRestApiV1.Standard.Models.Containers;
using CcipDirectoryAndConfigurationRestApiV1.Standard.Utilities;
using System.Collections.Generic;

TokenChainData tokenChainData = new TokenChainData
{
    ChainId = TokenChainDataChainId.FromNumber(156),
    ChainName = "chainName6",
    TokenAddress = "tokenAddress4",
    Decimals = 18,
    PoolType = PoolType.Usdc,
    PoolAddress = "poolAddress4",
    Name = "name2",
    Symbol = "symbol6",
    Destinations = new List<string>
    {
        "destinations4",
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

