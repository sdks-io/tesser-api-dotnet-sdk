# Payments

```csharp
PaymentsController paymentsController = client.PaymentsController;
```

## Class Name

`PaymentsController`

## Methods

* [Get Payments](../../doc/controllers/payments.md#get-payments)
* [Create Payment](../../doc/controllers/payments.md#create-payment)
* [Get Payment by Id](../../doc/controllers/payments.md#get-payment-by-id)
* [Update Payment](../../doc/controllers/payments.md#update-payment)
* [Review Payment](../../doc/controllers/payments.md#review-payment)


# Get Payments

Retrieve all payments for the authenticated user's organization.

```csharp
GetPaymentsAsync(
    string authorization,
    string startDate = null,
    string endDate = null,
    Models.PaymentType3Enum? paymentType = null,
    double? page = null,
    double? limit = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `startDate` | `string` | Query, Optional | Filter payments created on or after this ISO 8601 date. |
| `endDate` | `string` | Query, Optional | Filter payments created before this ISO 8601 date. |
| `paymentType` | [`PaymentType3Enum?`](../../doc/models/payment-type-3-enum.md) | Query, Optional | Filter payments by type ('withdrawal', 'deposit', 'onramp', 'offramp', 'payment', 'transfer'). |
| `page` | `double?` | Query, Optional | Page number for pagination (1-based). |
| `limit` | `double?` | Query, Optional | Number of items per page. |

## Response Type

[`Task<Models.PaymentListResponse>`](../../doc/models/payment-list-response.md)

## Example Usage

```csharp
string authorization = "Bearer <token>";
try
{
    PaymentListResponse result = await paymentsController.GetPaymentsAsync(authorization);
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


# Create Payment

Create a payment. Returns the created payment details.

```csharp
CreatePaymentAsync(
    string authorization,
    Models.CreatePaymentRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`CreatePaymentRequest`](../../doc/models/create-payment-request.md) | Body, Required | - |

## Response Type

[`Task<Models.PaymentResponse>`](../../doc/models/payment-response.md)

## Example Usage

```csharp
string authorization = "Bearer <token>";
CreatePaymentRequest body = new CreatePaymentRequest
{
    FromCurrency = "USDC",
    ToCurrency = "USDC",
    FromAmount = "0.01",
    ToAmount = "0.01",
    FromNetwork = "POLYGON",
    ToNetwork = "POLYGON",
    OrganizationReferenceId = "ref_123",
    OriginatorAccountId = "2113b166-5873-42fd-85fe-5b1a02940d43",
    SourceAccountId = "6de8a7e9-be79-4885-9b65-b25b11d38078",
    BeneficiaryAccountId = "53b7aabd-97bc-4a4f-9f9c-1c1c69474889",
};

try
{
    PaymentResponse result = await paymentsController.CreatePaymentAsync(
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


# Get Payment by Id

Retrieve a specific payment by ID.

```csharp
GetPaymentByIdAsync(
    string paymentId,
    string authorization)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `paymentId` | `string` | Template, Required | - |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |

## Response Type

[`Task<Models.PaymentResponse>`](../../doc/models/payment-response.md)

## Example Usage

```csharp
string paymentId = "paymentId2";
string authorization = "Bearer <token>";
try
{
    PaymentResponse result = await paymentsController.GetPaymentByIdAsync(
        paymentId,
        authorization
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


# Update Payment

Update a payment with accounts.

```csharp
UpdatePaymentAsync(
    string paymentId,
    string authorization,
    Models.UpdatePaymentRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `paymentId` | `string` | Template, Required | - |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`UpdatePaymentRequest`](../../doc/models/update-payment-request.md) | Body, Required | - |

## Response Type

[`Task<Models.PaymentResponse>`](../../doc/models/payment-response.md)

## Example Usage

```csharp
string paymentId = "paymentId2";
string authorization = "Bearer <token>";
UpdatePaymentRequest body = new UpdatePaymentRequest
{
    OriginatorAccountId = "2113b166-5873-42fd-85fe-5b1a02940d43",
    SourceAccountId = "6de8a7e9-be79-4885-9b65-b25b11d38078",
    BeneficiaryAccountId = "53b7aabd-97bc-4a4f-9f9c-1c1c69474889",
    OrganizationReferenceId = "ref_456",
};

try
{
    PaymentResponse result = await paymentsController.UpdatePaymentAsync(
        paymentId,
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


# Review Payment

Manually review and approve or reject a payment requiring risk review.

```csharp
ReviewPaymentAsync(
    Guid paymentId,
    string authorization,
    Models.ReviewPaymentRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `paymentId` | `Guid` | Template, Required | Unique identifier of the payment to review |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`ReviewPaymentRequest`](../../doc/models/review-payment-request.md) | Body, Required | - |

## Response Type

[`Task<Models.PaymentResponse>`](../../doc/models/payment-response.md)

## Example Usage

```csharp
Guid paymentId = new Guid("5a9c3e7f-2b1d-4f48-a6e0-8c4b2d1f9a3e");
string authorization = "Bearer <token>";
ReviewPaymentRequest body = new ReviewPaymentRequest
{
    IsApproved = true,
};

try
{
    PaymentResponse result = await paymentsController.ReviewPaymentAsync(
        paymentId,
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

