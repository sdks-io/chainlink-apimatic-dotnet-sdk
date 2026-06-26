
# Chain Details

*This model accepts additional fields of type object.*

## Structure

`ChainDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ChainId` | [`ChainDetailsChainId`](../../doc/models/containers/chain-details-chain-id.md) | Required | This is a container for one-of cases. |
| `DisplayName` | `string` | Required | Human-readable name of the chain. For supported chains, this comes from configuration. For unsupported chains, it is derived from the internalId. |
| `Selector` | `string` | Required | CCIP chain selector |
| `InternalId` | `string` | Required | Internal identifier for the chain |
| `FeeTokens` | [`ChainDetailsFeeTokens`](../../doc/models/containers/chain-details-fee-tokens.md) | Required | This is a container for one-of cases. |
| `Router` | `string` | Required | CCIP Router contract address. Empty string for unsupported chains. |
| `Rmn` | `string` | Required | Risk Management Network contract address. Empty string for unsupported chains. |
| `ChainType` | [`ChainType`](../../doc/models/chain-type.md) | Required | Type of blockchain |
| `ChainFamily` | [`ChainFamily`](../../doc/models/chain-family.md) | Required | Blockchain family grouping |
| `Supported` | `bool` | Required | Whether this chain is fully supported with complete configuration. Unsupported chains have minimal details (empty router, rmn, feeTokens). |
| `RegistryModule` | `string` | Optional | Registry Module contract address (EVM chains only) |
| `TokenAdminRegistry` | `string` | Optional | Token Admin Registry contract address (EVM and Aptos chains) |
| `TokenPoolFactory` | `string` | Optional | Token Pool Factory contract address (EVM chains only) |
| `FeeQuoter` | `string` | Optional | Fee Quoter address (Solana chains only) |
| `Mcms` | `string` | Optional | MCMS (Multi-Chain Management Service) address (Aptos chains only) |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CcipDirectoryAndConfigurationRestApiV1.Standard.Models;
using CcipDirectoryAndConfigurationRestApiV1.Standard.Models.Containers;
using CcipDirectoryAndConfigurationRestApiV1.Standard.Utilities;
using System.Collections.Generic;

ChainDetails chainDetails = new ChainDetails
{
    ChainId = ChainDetailsChainId.FromNumber(176),
    DisplayName = "displayName8",
    Selector = "selector6",
    InternalId = "internalId8",
    FeeTokens = ChainDetailsFeeTokens.FromListOfString(
        new List<string>
        {
            "String4",
        }
    ),
    Router = "router4",
    Rmn = "rmn0",
    ChainType = ChainType.Tron,
    ChainFamily = ChainFamily.Canton,
    Supported = false,
    RegistryModule = "registryModule2",
    TokenAdminRegistry = "tokenAdminRegistry0",
    TokenPoolFactory = "tokenPoolFactory8",
    FeeQuoter = "feeQuoter2",
    Mcms = "mcms8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

