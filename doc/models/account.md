
# Account

## Structure

`Account`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Unique identifier for the account. |
| `WorkspaceId` | `string` | Optional | ID of the workspace. |
| `TenantId` | [`AccountTenantId`](../../doc/models/containers/account-tenant-id.md) | Optional | This is a container for any-of cases. |
| `CounterpartyId` | [`AccountCounterpartyId`](../../doc/models/containers/account-counterparty-id.md) | Optional | This is a container for any-of cases. |
| `Type` | [`TypeEnum`](../../doc/models/type-enum.md) | Required | Account type. |
| `Name` | `string` | Required | Account name. |
| `BankName` | [`AccountBankName`](../../doc/models/containers/account-bank-name.md) | Optional | This is a container for any-of cases. |
| `BankCodeType` | [`AccountBankCodeType`](../../doc/models/containers/account-bank-code-type.md) | Optional | This is a container for any-of cases. |
| `BankIdentifierCode` | [`AccountBankIdentifierCode`](../../doc/models/containers/account-bank-identifier-code.md) | Optional | This is a container for any-of cases. |
| `CryptoWalletAddress` | [`AccountCryptoWalletAddress`](../../doc/models/containers/account-crypto-wallet-address.md) | Optional | This is a container for any-of cases. |
| `BankAccountNumber` | [`AccountBankAccountNumber`](../../doc/models/containers/account-bank-account-number.md) | Optional | This is a container for any-of cases. |
| `CreatedAt` | `string` | Required | Creation timestamp. |
| `UpdatedAt` | `string` | Required | Last update timestamp. |

## Example (as JSON)

```json
{
  "id": "id8",
  "workspace_id": "b53f6690-3242-4942-9907-885779632832",
  "type": "stablecoin_solana",
  "name": "name8",
  "created_at": "created_at6",
  "updated_at": "updated_at4",
  "tenant_id": "String9",
  "counterparty_id": "String7",
  "bank_name": "String7",
  "bank_code_type": "String5"
}
```

