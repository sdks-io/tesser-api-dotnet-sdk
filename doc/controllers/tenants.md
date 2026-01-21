# Tenants

```csharp
TenantsController tenantsController = client.TenantsController;
```

## Class Name

`TenantsController`

## Methods

* [Create 1](../../doc/controllers/tenants.md#create-1)
* [Find All 2](../../doc/controllers/tenants.md#find-all-2)
* [Find One 1](../../doc/controllers/tenants.md#find-one-1)
* [Update 2](../../doc/controllers/tenants.md#update-2)


# Create 1

Create a new tenant for your workspace. Tenants are business customers that integrate via APIs.

```csharp
Create1Async(
    string authorization,
    Models.CreateTenantRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`CreateTenantRequest`](../../doc/models/create-tenant-request.md) | Body, Required | - |

## Response Type

[`Task<Models.CreateTenantResponse>`](../../doc/models/create-tenant-response.md)

## Example Usage

```csharp
string authorization = "Bearer <token>";
CreateTenantRequest body = new CreateTenantRequest
{
    BusinessLegalName = "Acme Corporation",
    BusinessDba = CreateTenantRequestBusinessDba.FromString("Acme Co"),
    BusinessAddressCountry = CreateTenantRequestBusinessAddressCountry.FromString("US"),
    BusinessStreetAddress1 = CreateTenantRequestBusinessStreetAddress1.FromString("123 Corp Blvd"),
    BusinessStreetAddress2 = CreateTenantRequestBusinessStreetAddress2.FromString("Suite 100"),
    BusinessCity = CreateTenantRequestBusinessCity.FromString("New York"),
    BusinessState = CreateTenantRequestBusinessState.FromString("NY"),
    BusinessLegalEntityIdentifier = CreateTenantRequestBusinessLegalEntityIdentifier.FromString("123456789"),
    WebhookUrl = CreateTenantRequestWebhookUrl.FromString("https://example.com/webhooks/tesser"),
};

try
{
    CreateTenantResponse result = await tenantsController.Create1Async(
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

## Example Response *(as JSON)*

```json
{
  "data": {
    "id": "4e8c2a6f-1b9d-4f37-a5e0-7c3b8d2f1a9e",
    "workspace_id": "b53f6690-3242-4942-9907-885779632832",
    "business_legal_name": "Acme Corporation",
    "business_dba": "Acme Co",
    "business_address_country": "US",
    "business_street_address1": "123 Corp Blvd",
    "business_street_address2": "Suite 100",
    "business_city": "New York",
    "business_state": "NY",
    "business_legal_entity_identifier": "9876543210",
    "country": "US",
    "webhook_url": "https://acme.com/webhooks/tesser",
    "created_at": "2024-01-15T10:30:00.000Z",
    "updated_at": "2024-01-15T10:30:00.000Z"
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |


# Find All 2

Retrieve all tenants for your workspace with optional search filtering.

```csharp
FindAll2Async(
    string authorization,
    bool? includeSecure = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `includeSecure` | `bool?` | Query, Optional | Include secure fields (PII) |

## Response Type

[`Task<Models.TenantListResponse>`](../../doc/models/tenant-list-response.md)

## Example Usage

```csharp
string authorization = "Bearer <token>";
try
{
    TenantListResponse result = await tenantsController.FindAll2Async(authorization);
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


# Find One 1

Retrieve a specific tenant by its unique identifier

```csharp
FindOne1Async(
    string id,
    string authorization,
    bool? includeSecure = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | Tenant ID (UUID) |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `includeSecure` | `bool?` | Query, Optional | Include secure fields (PII) |

## Response Type

[`Task<Models.TenantResponse>`](../../doc/models/tenant-response.md)

## Example Usage

```csharp
string id = "4e8c2a6f-1b9d-4f37-a5e0-7c3b8d2f1a9e";
string authorization = "Bearer <token>";
try
{
    TenantResponse result = await tenantsController.FindOne1Async(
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

## Example Response *(as JSON)*

```json
{
  "data": {
    "id": "4e8c2a6f-1b9d-4f37-a5e0-7c3b8d2f1a9e",
    "workspace_id": "b53f6690-3242-4942-9907-885779632832",
    "business_legal_name": "Acme Corporation",
    "business_dba": "Acme Co",
    "business_address_country": "US",
    "business_street_address1": "123 Corp Blvd",
    "business_street_address2": "Suite 100",
    "business_city": "New York",
    "business_state": "NY",
    "business_legal_entity_identifier": "9876543210",
    "country": "US",
    "webhook_url": "https://acme.com/webhooks/tesser",
    "created_at": "2024-01-15T10:30:00.000Z",
    "updated_at": "2024-01-15T10:30:00.000Z"
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |


# Update 2

Update an existing tenant's information.

Only the following fields can be updated:

- business_legal_name
- business_dba
- business_address_country
- webhook_url

At least one field must be provided.

```csharp
Update2Async(
    string id,
    string authorization,
    Models.UpdateTenantRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | Tenant ID (UUID) |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`UpdateTenantRequest`](../../doc/models/update-tenant-request.md) | Body, Required | - |

## Response Type

[`Task<Models.UpdateTenantResponse>`](../../doc/models/update-tenant-response.md)

## Example Usage

```csharp
string id = "4e8c2a6f-1b9d-4f37-a5e0-7c3b8d2f1a9e";
string authorization = "Bearer <token>";
UpdateTenantRequest body = new UpdateTenantRequest
{
    BusinessDba = UpdateTenantRequestBusinessDba.FromString("Acme Corp Updated"),
    WebhookUrl = UpdateTenantRequestWebhookUrl.FromString("https://acme.com/webhooks/tesser"),
};

try
{
    UpdateTenantResponse result = await tenantsController.Update2Async(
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

## Example Response *(as JSON)*

```json
{
  "data": {
    "id": "4e8c2a6f-1b9d-4f37-a5e0-7c3b8d2f1a9e",
    "workspace_id": "b53f6690-3242-4942-9907-885779632832",
    "business_legal_name": "Acme Corporation",
    "business_dba": "Acme Corp Updated",
    "business_address_country": "US",
    "business_street_address1": "123 Corp Blvd",
    "business_street_address2": "Suite 100",
    "business_city": "New York",
    "business_state": "NY",
    "business_legal_entity_identifier": "9876543210",
    "country": "US",
    "webhook_url": "https://acme.com/webhooks/tesser",
    "created_at": "2024-01-15T10:30:00.000Z",
    "updated_at": "2024-03-01T12:00:00.000Z"
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |

