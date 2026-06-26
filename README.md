
# Getting Started with CCIP directory and configuration REST API (v1)

## Introduction

**Deprecation:** This CCIP Directory and configuration REST API (v1), including `/api/ccip/v1/*` on docs.chain.link, is **planned for deprecation soon**. Timelines and migration guidance will be published in the [CCIP Tools documentation](https://docs.chain.link/ccip/tools/). For new integrations, prefer the [CCIP Tools REST API (v2)](https://docs.chain.link/ccip/tools/api/) where it meets your needs.

REST API for CCIP supported chains, tokens, lanes, and related configuration on docs.chain.link. This is distinct from the CCIP Tools REST API (v2), which covers messages, lane latency, intents, and related tooling (https://docs.chain.link/ccip/tools/api/). For on-chain Solidity, Move, SVM, and TON interfaces, see https://docs.chain.link/ccip/api-reference.

To get started quickly, you can download our [Postman Collection](/api/ccip/v1/postman-collection.json) which includes all endpoints and example requests.

## Install the Package

If you are building with .NET CLI tools then you can also use the following command:

```bash
dotnet add package ChainlinkApimaticSDK --version 0.0.2
```

You can also view the package at:
https://www.nuget.org/packages/ChainlinkApimaticSDK/0.0.2

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/chainlink-apimatic-dotnet-sdk/tree/0.0.2/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Environment | [`Environment`](https://www.github.com/sdks-io/chainlink-apimatic-dotnet-sdk/tree/0.0.2/README.md#environments) | The API environment. <br> **Default: `Environment.Production`** |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(30)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](https://www.github.com/sdks-io/chainlink-apimatic-dotnet-sdk/tree/0.0.2/doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| LogBuilder | [`LogBuilder`](https://www.github.com/sdks-io/chainlink-apimatic-dotnet-sdk/tree/0.0.2/doc/log-builder.md) | Represents the logging configuration builder for API calls |

The API client can be initialized as follows:

### Code-Based Initialization

```csharp
using CcipDirectoryAndConfigurationRestApiV1.Standard;
using Microsoft.Extensions.Logging;

namespace ConsoleApp;

CcipDirectoryAndConfigurationRestApiV1Client client = new CcipDirectoryAndConfigurationRestApiV1Client.Builder()
    .HttpClientConfig(httpClientConfig =>
        httpClientConfig.Timeout(TimeSpan.FromSeconds(100)))
    .Environment(CcipDirectoryAndConfigurationRestApiV1.Standard.Environment.Production)
    .LoggingConfig(config => config
        .LogLevel(LogLevel.Information)
        .RequestConfig(reqConfig => reqConfig.Body(true))
        .ResponseConfig(respConfig => respConfig.Headers(true))
    )
    .Build();
```

### Configuration-Based Initialization

```csharp
using CcipDirectoryAndConfigurationRestApiV1.Standard;
using Microsoft.Extensions.Configuration;

namespace ConsoleApp;

// Build the IConfiguration using .NET conventions (JSON, environment, etc.)
var configuration = new ConfigurationBuilder()
    .AddJsonFile("config.json")
    .AddEnvironmentVariables() // [optional] read environment variables
    .Build();

// Instantiate your SDK and configure it from IConfiguration
var client = CcipDirectoryAndConfigurationRestApiV1Client
    .FromConfiguration(configuration.GetSection("CcipDirectoryAndConfigurationRestApiV1"));
```

See the [Configuration-Based Initialization](https://www.github.com/sdks-io/chainlink-apimatic-dotnet-sdk/tree/0.0.2/doc/configuration-based-initialization.md) section for details.

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| Production | **Default** Production server |
| Environment2 | Development server |

## List of APIs

* [Chains](https://www.github.com/sdks-io/chainlink-apimatic-dotnet-sdk/tree/0.0.2/doc/controllers/chains.md)
* [Tokens](https://www.github.com/sdks-io/chainlink-apimatic-dotnet-sdk/tree/0.0.2/doc/controllers/tokens.md)
* [Lanes](https://www.github.com/sdks-io/chainlink-apimatic-dotnet-sdk/tree/0.0.2/doc/controllers/lanes.md)

## SDK Infrastructure

### Configuration

* [Configuration-Based Initialization](https://www.github.com/sdks-io/chainlink-apimatic-dotnet-sdk/tree/0.0.2/doc/configuration-based-initialization.md)
* [HttpClientConfiguration](https://www.github.com/sdks-io/chainlink-apimatic-dotnet-sdk/tree/0.0.2/doc/http-client-configuration.md)
* [HttpClientConfigurationBuilder](https://www.github.com/sdks-io/chainlink-apimatic-dotnet-sdk/tree/0.0.2/doc/http-client-configuration-builder.md)
* [LogBuilder](https://www.github.com/sdks-io/chainlink-apimatic-dotnet-sdk/tree/0.0.2/doc/log-builder.md)
* [LogRequestBuilder](https://www.github.com/sdks-io/chainlink-apimatic-dotnet-sdk/tree/0.0.2/doc/log-request-builder.md)
* [LogResponseBuilder](https://www.github.com/sdks-io/chainlink-apimatic-dotnet-sdk/tree/0.0.2/doc/log-response-builder.md)
* [ProxyConfigurationBuilder](https://www.github.com/sdks-io/chainlink-apimatic-dotnet-sdk/tree/0.0.2/doc/proxy-configuration-builder.md)

### HTTP

* [HttpCallback](https://www.github.com/sdks-io/chainlink-apimatic-dotnet-sdk/tree/0.0.2/doc/http-callback.md)
* [HttpContext](https://www.github.com/sdks-io/chainlink-apimatic-dotnet-sdk/tree/0.0.2/doc/http-context.md)
* [HttpRequest](https://www.github.com/sdks-io/chainlink-apimatic-dotnet-sdk/tree/0.0.2/doc/http-request.md)
* [HttpResponse](https://www.github.com/sdks-io/chainlink-apimatic-dotnet-sdk/tree/0.0.2/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/sdks-io/chainlink-apimatic-dotnet-sdk/tree/0.0.2/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/sdks-io/chainlink-apimatic-dotnet-sdk/tree/0.0.2/doc/api-exception.md)
* [ApiResponse](https://www.github.com/sdks-io/chainlink-apimatic-dotnet-sdk/tree/0.0.2/doc/api-response.md)
* [ApiHelper](https://www.github.com/sdks-io/chainlink-apimatic-dotnet-sdk/tree/0.0.2/doc/api-helper.md)
* [CustomDateTimeConverter](https://www.github.com/sdks-io/chainlink-apimatic-dotnet-sdk/tree/0.0.2/doc/custom-date-time-converter.md)
* [UnixDateTimeConverter](https://www.github.com/sdks-io/chainlink-apimatic-dotnet-sdk/tree/0.0.2/doc/unix-date-time-converter.md)

