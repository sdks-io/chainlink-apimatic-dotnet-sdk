# Lanes

Cross-chain lane information endpoints

```csharp
LanesApi lanesApi = client.LanesApi;
```

## Class Name

`LanesApi`


# Get Lanes

Returns information about Cross-Chain Interoperability Protocol (CCIP) lanes between supported chains. Each lane represents a unidirectional connection from a source chain to a destination chain, with associated onRamp and offRamp contracts and supported tokens.

```csharp
GetLanesAsync(
    Models.Environment3 environment,
    string sourceChainId = null,
    string destinationChainId = null,
    string sourceSelector = null,
    string destinationSelector = null,
    string sourceInternalId = null,
    string destinationInternalId = null,
    string version = null,
    Models.OutputKey? outputKey = Models.OutputKey.ChainId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `environment` | [`Environment3`](../../doc/models/environment-3.md) | Query, Required | The network environment to query |
| `sourceChainId` | `string` | Query, Optional | Filter by source chain ID. Multiple chain IDs can be specified using comma-separated values |
| `destinationChainId` | `string` | Query, Optional | Filter by destination chain ID. Multiple chain IDs can be specified using comma-separated values |
| `sourceSelector` | `string` | Query, Optional | Filter by source chain CCIP selector. Multiple selectors can be specified using comma-separated values |
| `destinationSelector` | `string` | Query, Optional | Filter by destination chain CCIP selector. Multiple selectors can be specified using comma-separated values |
| `sourceInternalId` | `string` | Query, Optional | Filter by source chain internal identifier. Multiple IDs can be specified using comma-separated values |
| `destinationInternalId` | `string` | Query, Optional | Filter by destination chain internal identifier. Multiple IDs can be specified using comma-separated values |
| `version` | `string` | Query, Optional | Filter by lane version. Only lanes where both onRamp and offRamp match the specified version will be returned |
| `outputKey` | [`OutputKey?`](../../doc/models/output-key.md) | Query, Optional | Key format to use for organizing the lane keys in the response<br><br>**Default**: `OutputKey.chainId` |

## Response Type

**200**: Successful response with lane data

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.LaneApiResponse](../../doc/models/lane-api-response.md).

## Example Usage

```csharp
Environment3 environment = Environment3.Mainnet;
string sourceChainId = "1,56";
string destinationChainId = "137,42161";
string sourceSelector = "5009297550715157269";
string destinationSelector = "4949039107694359620";
string sourceInternalId = "ethereum-mainnet";
string destinationInternalId = "polygon-mainnet";
string version = "1.6.0";
OutputKey? outputKey = OutputKey.ChainId;
try
{
    ApiResponse<LaneApiResponse> result = await lanesApi.GetLanesAsync(
        environment,
        sourceChainId,
        destinationChainId,
        sourceSelector,
        destinationSelector,
        sourceInternalId,
        destinationInternalId,
        version,
        outputKey
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ErrorResponseException)
    {
       // TODO: Handle ErrorResponseException exception here
    }
}
```

## Example Response *(as JSON)*

```json
{
  "metadata": {
    "environment": "mainnet",
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "123e4567-e89b-12d3-a456-426614174000",
    "ignoredLaneCount": 0,
    "validLaneCount": 2
  },
  "data": {
    "1_to_56": {
      "sourceChain": {
        "chainId": 1,
        "displayName": "Ethereum Mainnet",
        "selector": "5009297550715157269",
        "internalId": "ethereum-mainnet"
      },
      "destinationChain": {
        "chainId": 56,
        "displayName": "BNB Smart Chain",
        "selector": "13264668187771770619",
        "internalId": "bsc-mainnet"
      },
      "onRamp": {
        "address": "0x925228D7B82d883Dde340A55Fe8e6dA56244A22C",
        "version": "1.6.0",
        "enforceOutOfOrder": false
      },
      "offRamp": {
        "address": "0xdf85c8381954694E74abD07488f452b374A4B4cC",
        "version": "1.6.0"
      },
      "supportedTokens": [
        "LINK",
        "CCIP-BnM",
        "USDC"
      ]
    },
    "1_to_137": {
      "sourceChain": {
        "chainId": 1,
        "displayName": "Ethereum Mainnet",
        "selector": "5009297550715157269",
        "internalId": "ethereum-mainnet"
      },
      "destinationChain": {
        "chainId": 137,
        "displayName": "Polygon Mainnet",
        "selector": "4051577828743386545",
        "internalId": "polygon-mainnet"
      },
      "onRamp": {
        "address": "0x3df8dAe2d123081c4D5E946E655F7c109B9Dd630",
        "version": "1.5.0"
      },
      "offRamp": {
        "address": "0x0af338C8545eb6265FedC01BEca4cAe0d94DA9Da",
        "version": "1.5.0"
      },
      "supportedTokens": [
        "LINK",
        "USDC"
      ]
    }
  },
  "ignored": []
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad request - invalid parameters | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Internal server error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |

