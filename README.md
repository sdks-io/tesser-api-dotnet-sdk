
# Getting Started with Tesser API (v1)

## Introduction

The Tesser Payments Platform API documentation (v1)

## Install the Package

If you are building with .NET CLI tools then you can also use the following command:

```bash
dotnet add package TesserApiSDK --version 1.0.0
```

You can also view the package at:
https://www.nuget.org/packages/TesserApiSDK/1.0.0

## Test the SDK

The generated SDK also contain one or more Tests, which are contained in the Tests project. In order to invoke these test cases, you will need `NUnit 3.0 Test Adapter Extension` for Visual Studio. Once the SDK is complied, the test cases should appear in the Test Explorer window. Here, you can click `Run All` to execute these test cases.

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(100)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| BearerAuthCredentials | [`BearerAuthCredentials`](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

The API client can be initialized as follows:

### Code-Based Initialization

```csharp
using TesserAPIV1.Standard;
using TesserAPIV1.Standard.Authentication;

namespace ConsoleApp;

TesserAPIV1Client client = new TesserAPIV1Client.Builder()
    .BearerAuthCredentials(
        new BearerAuthModel.Builder(
            "AccessToken"
        )
        .Build())
    .Build();
```

### Configuration-Based Initialization

```csharp
using TesserAPIV1.Standard;
using Microsoft.Extensions.Configuration;

namespace ConsoleApp;

// Build the IConfiguration using .NET conventions (JSON, environment, etc.)
var configuration = new ConfigurationBuilder()
    .AddJsonFile("config.json")
    .AddEnvironmentVariables() // [optional] read environment variables
    .Build();

// Instantiate your SDK and configure it from IConfiguration
var client = TesserAPIV1Client
    .FromConfiguration(configuration.GetSection("TesserAPIV1"));
```

See the [Configuration-Based Initialization](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/configuration-based-initialization.md) section for details.

## Authorization

This API uses the following authentication schemes.

* [`bearer (OAuth 2 Bearer token)`](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/auth/oauth-2-bearer-token.md)

## List of APIs

* [Payments](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/controllers/payments.md)
* [Health](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/controllers/health.md)
* [Accounts](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/controllers/accounts.md)
* [Currencies](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/controllers/currencies.md)
* [Counterparties](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/controllers/counterparties.md)
* [Tenants](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/controllers/tenants.md)
* [Networks](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/controllers/networks.md)
* [Experimental](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/controllers/experimental.md)
* [Treasury](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/controllers/treasury.md)

## SDK Infrastructure

### Configuration

* [Configuration-Based Initialization](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/configuration-based-initialization.md)
* [HttpClientConfiguration](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/http-client-configuration.md)
* [HttpClientConfigurationBuilder](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/http-client-configuration-builder.md)
* [ProxyConfigurationBuilder](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/proxy-configuration-builder.md)

### HTTP

* [HttpCallback](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/http-callback.md)
* [HttpContext](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/http-context.md)
* [HttpRequest](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/http-request.md)
* [HttpResponse](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/api-exception.md)
* [ApiHelper](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/api-helper.md)
* [CustomDateTimeConverter](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/custom-date-time-converter.md)
* [UnixDateTimeConverter](https://www.github.com/sdks-io/tesser-api-dotnet-sdk/tree/1.0.0/doc/unix-date-time-converter.md)

