# Experimental

```csharp
ExperimentalController experimentalController = client.ExperimentalController;
```

## Class Name

`ExperimentalController`


# Execute Payment

Accepts a signature for a payment step. Currently echoes the request, structured for future execution logic.

```csharp
ExecutePaymentAsync(
    string paymentId,
    string stepId,
    string authorization,
    Models.ExecutePaymentRequestDto body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `paymentId` | `string` | Template, Required | Payment ID to execute. |
| `stepId` | `string` | Template, Required | Transfer step ID to execute. |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`ExecutePaymentRequestDto`](../../doc/models/execute-payment-request-dto.md) | Body, Required | - |

## Response Type

[`Task<Models.PaymentResponse>`](../../doc/models/payment-response.md)

## Example Usage

```csharp
string paymentId = "payment_id0";
string stepId = "step_id4";
string authorization = "Bearer <token>";
ExecutePaymentRequestDto body = new ExecutePaymentRequestDto
{
    Signature = "0xabcdef1234567890abcdef1234567890abcdef1234567890abcdef1234567890",
    TurnkeyStamp = new TurnkeyStamp
    {
        StampHeaderName = "X-Stamp",
        StampHeaderValue = "...",
        TurnkeyBody = "...",
    },
};

try
{
    PaymentResponse result = await experimentalController.ExecutePaymentAsync(
        paymentId,
        stepId,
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

