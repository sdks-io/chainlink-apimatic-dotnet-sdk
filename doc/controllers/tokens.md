# Tokens

Token information endpoints

```csharp
TokensApi tokensApi = client.TokensApi;
```

## Class Name

`TokensApi`


# Get Tokens

Returns information about Cross-Chain Interoperability Protocol (CCIP) supported tokens. The response includes token details organized by token symbol, with chain-specific information nested under each token and indexed by chain ID or selector (depending on the outputKey parameter).

```csharp
GetTokensAsync(
    Models.Environment3 environment,
    string tokenId = null,
    string chainId = null,
    Models.OutputKey? outputKey = Models.OutputKey.ChainId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `environment` | [`Environment3`](../../doc/models/environment-3.md) | Query, Required | The network environment to query |
| `tokenId` | `string` | Query, Optional | Filter by token canonical identifier (e.g., "LINK" for Chainlink token, or "LINK,ETH" for multiple tokens) |
| `chainId` | `string` | Query, Optional | Filter by chain ID where the token is supported (e.g., "1" for Ethereum, or "1,56" for Ethereum and BSC) |
| `outputKey` | [`OutputKey?`](../../doc/models/output-key.md) | Query, Optional | Key to use for organizing the response data<br><br>**Default**: `OutputKey.chainId` |

## Response Type

**200**: Successful response with token data

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TokenApiResponse](../../doc/models/token-api-response.md).

## Example Usage

```csharp
Environment3 environment = Environment3.Mainnet;
string tokenId = "LINK,ETH";
string chainId = "1,56";
OutputKey? outputKey = OutputKey.ChainId;
try
{
    ApiResponse<TokenApiResponse> result = await tokensApi.GetTokensAsync(
        environment,
        tokenId,
        chainId,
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request parameters | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Internal server error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |

