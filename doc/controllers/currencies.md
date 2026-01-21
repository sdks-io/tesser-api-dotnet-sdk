# Currencies

```csharp
CurrenciesController currenciesController = client.CurrenciesController;
```

## Class Name

`CurrenciesController`


# Get Currencies

Retrieve list of all supported currencies (crypto and fiat). Returns an array with currency name, key, decimals, and network information.

```csharp
GetCurrenciesAsync(
    string authorization)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |

## Response Type

[`Task<List<Models.Currency>>`](../../doc/models/currency.md)

## Example Usage

```csharp
string authorization = "Bearer <token>";
try
{
    List<Currency> result = await currenciesController.GetCurrenciesAsync(authorization);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |

