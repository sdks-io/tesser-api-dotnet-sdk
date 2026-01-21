# Treasury

```csharp
TreasuryController treasuryController = client.TreasuryController;
```

## Class Name

`TreasuryController`

## Methods

* [Create Deposit](../../doc/controllers/treasury.md#create-deposit)
* [Create Withdrawal](../../doc/controllers/treasury.md#create-withdrawal)


# Create Deposit

Create a deposit payment.

```csharp
CreateDepositAsync(
    string authorization,
    Models.CreateDepositRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`CreateDepositRequest`](../../doc/models/create-deposit-request.md) | Body, Required | - |

## Response Type

[`Task<Models.PaymentResponse>`](../../doc/models/payment-response.md)

## Example Usage

```csharp
string authorization = "Bearer <token>";
CreateDepositRequest body = new CreateDepositRequest
{
    FromCurrency = "USD",
    ToCurrency = "USDC",
    ToAccountId = "44031e7e-d416-45f0-a46b-ded12b9751ca",
    ToNetwork = "ETHEREUM",
    FromAmount = "1000",
};

try
{
    PaymentResponse result = await treasuryController.CreateDepositAsync(
        authorization,
        body
    );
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


# Create Withdrawal

Create a withdrawal payment.

```csharp
CreateWithdrawalAsync(
    string authorization,
    Models.CreateWithdrawalRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`CreateWithdrawalRequest`](../../doc/models/create-withdrawal-request.md) | Body, Required | - |

## Response Type

[`Task<Models.PaymentResponse>`](../../doc/models/payment-response.md)

## Example Usage

```csharp
string authorization = "Bearer <token>";
CreateWithdrawalRequest body = new CreateWithdrawalRequest
{
    ToAccountId = "44031e7e-d416-45f0-a46b-ded12b9751ca",
    FromCurrency = "USDC",
    ToCurrency = "USD",
    FromAccountId = "55042f8f-e527-56f1-b57c-eef23ca862db",
    FromNetwork = "ETHEREUM",
    FromAmount = "1000",
};

try
{
    PaymentResponse result = await treasuryController.CreateWithdrawalAsync(
        authorization,
        body
    );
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

