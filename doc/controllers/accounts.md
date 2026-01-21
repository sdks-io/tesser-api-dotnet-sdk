# Accounts

```csharp
AccountsController accountsController = client.AccountsController;
```

## Class Name

`AccountsController`

## Methods

* [Find All](../../doc/controllers/accounts.md#find-all)
* [Create Bank](../../doc/controllers/accounts.md#create-bank)
* [Create Wallet](../../doc/controllers/accounts.md#create-wallet)
* [Find One 2](../../doc/controllers/accounts.md#find-one-2)
* [Update](../../doc/controllers/accounts.md#update)


# Find All

Retrieve all accounts (both bank and wallet accounts) for your workspace.

```csharp
FindAllAsync(
    string authorization,
    Models.Type4Enum? type = null,
    string tenantId = null,
    string counterpartyId = null,
    bool? includeSensitive = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `type` | [`Type4Enum?`](../../doc/models/type-4-enum.md) | Query, Optional | Filter by account type |
| `tenantId` | `string` | Query, Optional | Filter by tenant ID. At most one of tenant_id or counterparty_id may be provided. |
| `counterpartyId` | `string` | Query, Optional | Filter by counterparty ID. At most one of tenant_id or counterparty_id may be provided. |
| `includeSensitive` | `bool?` | Query, Optional | If true, includes sensitive fields like bank_account_number. |

## Response Type

[`Task<Models.AccountListResponse>`](../../doc/models/account-list-response.md)

## Example Usage

```csharp
string authorization = "Bearer <token>";
try
{
    AccountListResponse result = await accountsController.FindAllAsync(authorization);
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


# Create Bank

Create a new fiat bank account.

```csharp
CreateBankAsync(
    string authorization,
    Models.CreateBankRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`CreateBankRequest`](../../doc/models/create-bank-request.md) | Body, Required | Bank account details |

## Response Type

[`Task<Models.CreateBankResponse>`](../../doc/models/create-bank-response.md)

## Example Usage

```csharp
string authorization = "Bearer <token>";
CreateBankRequest body = new CreateBankRequest
{
    Name = "Operating Account - EU",
    BankName = "Chase Bank",
    BankCodeType = "SWIFT",
    BankIdentifierCode = "CHASUS33",
    BankAccountNumber = "123456789",
    CounterpartyId = "2a7e1c9f-4b3d-4a82-b6e0-8f5c2d1a9b3e",
};

try
{
    CreateBankResponse result = await accountsController.CreateBankAsync(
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


# Create Wallet

Create a new stablecoin wallet account.

```csharp
CreateWalletAsync(
    string authorization,
    Models.CreateWalletRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`CreateWalletRequest`](../../doc/models/create-wallet-request.md) | Body, Required | Wallet account details |

## Response Type

[`Task<Models.CreateWalletResponse>`](../../doc/models/create-wallet-response.md)

## Example Usage

```csharp
string authorization = "Bearer <token>";
CreateWalletRequest body = new CreateWalletRequest
{
    WorkspaceId = "b53f6690-3242-4942-9907-885779632832",
    Name = "Treasury Wallet (Omnibus)",
    Type = Type3Enum.StablecoinEthereum,
    Signature = "eyJwdWJsaWNLZXkiOiJwdWJfZXhhbXBsZSIsInNpZ25hdHVyZSI6InNpZ19leGFtcGxlIiwic2NoZW1lIjoiRUQyNTUxOSJ9",
};

try
{
    CreateWalletResponse result = await accountsController.CreateWalletAsync(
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


# Find One 2

Retrieve a specific account (wallet or bank) by its unique identifier

```csharp
FindOne2Async(
    string id,
    string authorization,
    bool? includeSensitive = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | Account ID (UUID) |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `includeSensitive` | `bool?` | Query, Optional | If true, includes sensitive fields like bank_account_number. |

## Response Type

[`Task<Models.AccountResponse>`](../../doc/models/account-response.md)

## Example Usage

```csharp
string id = "7a3d8f2e-6b4c-4a91-b8e5-2f9c1d7e3a0b";
string authorization = "Bearer <token>";
try
{
    AccountResponse result = await accountsController.FindOne2Async(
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


# Update

Update an existing account's information.

```csharp
UpdateAsync(
    string id,
    string authorization,
    Models.UpdateAccountRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | Account ID (UUID) |
| `authorization` | `string` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`UpdateAccountRequest`](../../doc/models/update-account-request.md) | Body, Required | - |

## Response Type

[`Task<Models.UpdateAccountResponse>`](../../doc/models/update-account-response.md)

## Example Usage

```csharp
string id = "7a3d8f2e-6b4c-4a91-b8e5-2f9c1d7e3a0b";
string authorization = "Bearer <token>";
UpdateAccountRequest body = new UpdateAccountRequest
{
    Name = "Updated Treasury Wallet",
};

try
{
    UpdateAccountResponse result = await accountsController.UpdateAsync(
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

