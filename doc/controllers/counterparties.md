# Counterparties

```csharp
CounterpartiesController counterpartiesController = client.CounterpartiesController;
```

## Class Name

`CounterpartiesController`

## Methods

* [Create](../../doc/controllers/counterparties.md#create)
* [Find All 1](../../doc/controllers/counterparties.md#find-all-1)
* [Find One](../../doc/controllers/counterparties.md#find-one)
* [Update 1](../../doc/controllers/counterparties.md#update-1)


# Create

Create a new counterparty for your workspace.

A counterparty is any external party that your organization transacts with,
such as vendors, customers, or partners.

**Classifications:**

- **individual**: A natural person (requires first/last name)
- **business**: A legal entity (requires legal name)

```csharp
CreateAsync(
    string authorization,
    Models.CreateCounterpartyRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`CreateCounterpartyRequest`](../../doc/models/create-counterparty-request.md) | Body, Required | - |

## Response Type

[`Task<Models.CreateCounterpartyResponse>`](../../doc/models/create-counterparty-response.md)

## Example Usage

```csharp
string authorization = "Bearer <token>";
CreateCounterpartyRequest body = new CreateCounterpartyRequest
{
    Classification = ClassificationEnum.Individual,
    IndividualFirstName = CreateCounterpartyRequestIndividualFirstName.FromString("John"),
    IndividualLastName = CreateCounterpartyRequestIndividualLastName.FromString("Doe"),
    IndividualAddressCountry = CreateCounterpartyRequestIndividualAddressCountry.FromString("US"),
    IndividualDateOfBirth = CreateCounterpartyRequestIndividualDateOfBirth.FromString("1980-01-01"),
    IndividualNationalIdentificationNumber = CreateCounterpartyRequestIndividualNationalIdentificationNumber.FromString("123456789"),
    IndividualStreetAddress1 = CreateCounterpartyRequestIndividualStreetAddress1.FromString("123 Main St"),
    IndividualStreetAddress2 = CreateCounterpartyRequestIndividualStreetAddress2.FromString("Apt 4B"),
    IndividualCity = CreateCounterpartyRequestIndividualCity.FromString("New York"),
    IndividualState = CreateCounterpartyRequestIndividualState.FromString("NY"),
    IndividualPostalCode = CreateCounterpartyRequestIndividualPostalCode.FromString("10001"),
};

try
{
    CreateCounterpartyResponse result = await counterpartiesController.CreateAsync(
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


# Find All 1

Retrieve all counterparties for your workspace with optional filtering.

Use query parameters to filter results:

- **classification**: Filter by 'individual' or 'business'

```csharp
FindAll1Async(
    string authorization,
    Models.Classification7Enum? classification = null,
    bool? includeSecure = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `classification` | [`Classification7Enum?`](../../doc/models/classification-7-enum.md) | Query, Optional | Filter by classification |
| `includeSecure` | `bool?` | Query, Optional | Include secure fields (PII) |

## Response Type

[`Task<Models.CounterpartyListResponse>`](../../doc/models/counterparty-list-response.md)

## Example Usage

```csharp
string authorization = "Bearer <token>";
try
{
    CounterpartyListResponse result = await counterpartiesController.FindAll1Async(authorization);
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


# Find One

Retrieve a specific counterparty by its unique identifier

```csharp
FindOneAsync(
    string id,
    string authorization,
    Models.Classification7Enum? classification = null,
    bool? includeSecure = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | Counterparty ID (UUID) |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `classification` | [`Classification7Enum?`](../../doc/models/classification-7-enum.md) | Query, Optional | Filter by classification ('individual' or 'business'). |
| `includeSecure` | `bool?` | Query, Optional | Include secure fields (PII) |

## Response Type

[`Task<Models.CounterpartyResponse>`](../../doc/models/counterparty-response.md)

## Example Usage

```csharp
string id = "3e9a7c2f-1b8d-4e56-a0f3-5c2d8b1e9a7f";
string authorization = "Bearer <token>";
try
{
    CounterpartyResponse result = await counterpartiesController.FindOneAsync(
        id,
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


# Update 1

Update an existing counterparty's information.

Only provide the fields you want to update. At least one field must be provided.

**Note:** If changing classification from 'individual' to 'business' (or vice versa),
make sure to also provide the appropriate fields for the new classification.

```csharp
Update1Async(
    string id,
    string authorization,
    Models.UpdateCounterpartyRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | Counterparty ID (UUID) |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`UpdateCounterpartyRequest`](../../doc/models/update-counterparty-request.md) | Body, Required | - |

## Response Type

[`Task<Models.UpdateCounterpartyResponse>`](../../doc/models/update-counterparty-response.md)

## Example Usage

```csharp
string id = "3e9a7c2f-1b8d-4e56-a0f3-5c2d8b1e9a7f";
string authorization = "Bearer <token>";
UpdateCounterpartyRequest body = new UpdateCounterpartyRequest
{
};

try
{
    UpdateCounterpartyResponse result = await counterpartiesController.Update1Async(
        id,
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

