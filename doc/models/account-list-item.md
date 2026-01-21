
# Account List Item

## Structure

`AccountListItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Unique identifier for the account. |
| `WorkspaceId` | `string` | Optional | ID of the workspace. |
| `TenantId` | [`AccountListItemTenantId`](../../doc/models/containers/account-list-item-tenant-id.md) | Optional | This is a container for any-of cases. |
| `CounterpartyId` | [`AccountListItemCounterpartyId`](../../doc/models/containers/account-list-item-counterparty-id.md) | Optional | This is a container for any-of cases. |
| `Type` | [`TypeEnum`](../../doc/models/type-enum.md) | Required | Account type. |
| `Name` | `string` | Required | Account name. |
| `BankName` | [`AccountListItemBankName`](../../doc/models/containers/account-list-item-bank-name.md) | Optional | This is a container for any-of cases. |
| `BankCodeType` | [`AccountListItemBankCodeType`](../../doc/models/containers/account-list-item-bank-code-type.md) | Optional | This is a container for any-of cases. |
| `BankIdentifierCode` | [`AccountListItemBankIdentifierCode`](../../doc/models/containers/account-list-item-bank-identifier-code.md) | Optional | This is a container for any-of cases. |
| `CryptoWalletAddress` | [`AccountListItemCryptoWalletAddress`](../../doc/models/containers/account-list-item-crypto-wallet-address.md) | Optional | This is a container for any-of cases. |
| `BankAccountNumber` | [`AccountListItemBankAccountNumber`](../../doc/models/containers/account-list-item-bank-account-number.md) | Optional | This is a container for any-of cases. |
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
  "counterparty_id": "String5",
  "bank_name": "String5",
  "bank_code_type": "String5"
}
```

