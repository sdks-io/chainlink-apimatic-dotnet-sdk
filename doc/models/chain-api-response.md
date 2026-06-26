
# Chain Api Response

*This model accepts additional fields of type object.*

## Structure

`ChainApiResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Metadata` | [`ChainMetadata`](../../doc/models/chain-metadata.md) | Required | - |
| `Data` | [`Data`](../../doc/models/data.md) | Required | Chain details grouped by chain family |
| `Ignored` | [`List<ChainConfigError>`](../../doc/models/chain-config-error.md) | Required | List of chains that could not be configured |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CcipDirectoryAndConfigurationRestApiV1.Standard.Models;
using CcipDirectoryAndConfigurationRestApiV1.Standard.Models.Containers;
using CcipDirectoryAndConfigurationRestApiV1.Standard.Utilities;
using System.Collections.Generic;
using System.Globalization;

ChainApiResponse chainApiResponse = new ChainApiResponse
{
    Metadata = new ChainMetadata
    {
        Environment = Environment.Mainnet,
        Timestamp = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
            provider: CultureInfo.InvariantCulture,
            DateTimeStyles.RoundtripKind),
        RequestId = new Guid("000009f4-0000-0000-0000-000000000000"),
        IgnoredChainCount = 134,
        ValidChainCount = 148,
        SearchQuery = "searchQuery4",
        SearchType = SearchType.Selector,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Data = new Data
    {
        Evm = new Dictionary<string, ChainDetails>
        {
            ["key0"] = new ChainDetails
            {
                ChainId = ChainDetailsChainId.FromNumber(136),
                DisplayName = "displayName2",
                Selector = "selector6",
                InternalId = "internalId8",
                FeeTokens = ChainDetailsFeeTokens.FromListOfString(
                    new List<string>
                    {
                        "String4",
                        "String5",
                    }
                ),
                Router = "router4",
                Rmn = "rmn0",
                ChainType = ChainType.Sui,
                ChainFamily = ChainFamily.Canton,
                Supported = false,
                RegistryModule = "registryModule8",
                TokenAdminRegistry = "tokenAdminRegistry0",
                TokenPoolFactory = "tokenPoolFactory8",
                FeeQuoter = "feeQuoter2",
                Mcms = "mcms8",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        Solana = new Dictionary<string, ChainDetails>
        {
            ["key0"] = new ChainDetails
            {
                ChainId = ChainDetailsChainId.FromNumber(10),
                DisplayName = "displayName8",
                Selector = "selector6",
                InternalId = "internalId8",
                FeeTokens = ChainDetailsFeeTokens.FromListOfString(
                    new List<string>
                    {
                        "String4",
                        "String5",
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
            },
            ["key1"] = new ChainDetails
            {
                ChainId = ChainDetailsChainId.FromNumber(10),
                DisplayName = "displayName8",
                Selector = "selector6",
                InternalId = "internalId8",
                FeeTokens = ChainDetailsFeeTokens.FromListOfString(
                    new List<string>
                    {
                        "String4",
                        "String5",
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
            },
            ["key2"] = new ChainDetails
            {
                ChainId = ChainDetailsChainId.FromNumber(10),
                DisplayName = "displayName8",
                Selector = "selector6",
                InternalId = "internalId8",
                FeeTokens = ChainDetailsFeeTokens.FromListOfString(
                    new List<string>
                    {
                        "String4",
                        "String5",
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
            },
        },
        Aptos = new Dictionary<string, ChainDetails>
        {
            ["key0"] = new ChainDetails
            {
                ChainId = ChainDetailsChainId.FromNumber(64),
                DisplayName = "displayName6",
                Selector = "selector8",
                InternalId = "internalId0",
                FeeTokens = ChainDetailsFeeTokens.FromListOfString(
                    new List<string>
                    {
                        "String2",
                        "String3",
                        "String4",
                    }
                ),
                Router = "router6",
                Rmn = "rmn8",
                ChainType = ChainType.Solana,
                ChainFamily = ChainFamily.Solana,
                Supported = false,
                RegistryModule = "registryModule0",
                TokenAdminRegistry = "tokenAdminRegistry2",
                TokenPoolFactory = "tokenPoolFactory0",
                FeeQuoter = "feeQuoter4",
                Mcms = "mcms0",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["key1"] = new ChainDetails
            {
                ChainId = ChainDetailsChainId.FromNumber(64),
                DisplayName = "displayName6",
                Selector = "selector8",
                InternalId = "internalId0",
                FeeTokens = ChainDetailsFeeTokens.FromListOfString(
                    new List<string>
                    {
                        "String2",
                        "String3",
                        "String4",
                    }
                ),
                Router = "router6",
                Rmn = "rmn8",
                ChainType = ChainType.Solana,
                ChainFamily = ChainFamily.Solana,
                Supported = false,
                RegistryModule = "registryModule0",
                TokenAdminRegistry = "tokenAdminRegistry2",
                TokenPoolFactory = "tokenPoolFactory0",
                FeeQuoter = "feeQuoter4",
                Mcms = "mcms0",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        Sui = new Dictionary<string, ChainDetails>
        {
            ["key0"] = new ChainDetails
            {
                ChainId = ChainDetailsChainId.FromNumber(216),
                DisplayName = "displayName4",
                Selector = "selector0",
                InternalId = "internalId2",
                FeeTokens = ChainDetailsFeeTokens.FromListOfString(
                    new List<string>
                    {
                        "String0",
                        "String1",
                    }
                ),
                Router = "router8",
                Rmn = "rmn6",
                ChainType = ChainType.Tron,
                ChainFamily = ChainFamily.Canton,
                Supported = false,
                RegistryModule = "registryModule8",
                TokenAdminRegistry = "tokenAdminRegistry4",
                TokenPoolFactory = "tokenPoolFactory2",
                FeeQuoter = "feeQuoter6",
                Mcms = "mcms2",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        Tron = new Dictionary<string, ChainDetails>
        {
            ["key0"] = new ChainDetails
            {
                ChainId = ChainDetailsChainId.FromNumber(140),
                DisplayName = "displayName2",
                Selector = "selector2",
                InternalId = "internalId4",
                FeeTokens = ChainDetailsFeeTokens.FromListOfString(
                    new List<string>
                    {
                        "String8",
                        "String9",
                    }
                ),
                Router = "router0",
                Rmn = "rmn6",
                ChainType = ChainType.Tron,
                ChainFamily = ChainFamily.Starknet,
                Supported = false,
                RegistryModule = "registryModule6",
                TokenAdminRegistry = "tokenAdminRegistry6",
                TokenPoolFactory = "tokenPoolFactory4",
                FeeQuoter = "feeQuoter8",
                Mcms = "mcms4",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Ignored = new List<ChainConfigError>
    {
        new ChainConfigError
        {
            ChainId = 192,
            NetworkId = "networkId6",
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

