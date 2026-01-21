
# Account Safe

## Structure

`AccountSafe`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Unique identifier for the account. |
| `WorkspaceId` | `string` | Optional | ID of the workspace. |
| `TenantId` | [`AccountSafeTenantId`](../../doc/models/containers/account-safe-tenant-id.md) | Optional | This is a container for any-of cases. |
| `CounterpartyId` | [`AccountSafeCounterpartyId`](../../doc/models/containers/account-safe-counterparty-id.md) | Optional | This is a container for any-of cases. |
| `Type` | [`TypeEnum`](../../doc/models/type-enum.md) | Required | Account type. |
| `Name` | `string` | Required | Account name. |
| `BankName` | [`AccountSafeBankName`](../../doc/models/containers/account-safe-bank-name.md) | Optional | This is a container for any-of cases. |
| `BankCodeType` | [`AccountSafeBankCodeType`](../../doc/models/containers/account-safe-bank-code-type.md) | Optional | This is a container for any-of cases. |
| `BankIdentifierCode` | [`AccountSafeBankIdentifierCode`](../../doc/models/containers/account-safe-bank-identifier-code.md) | Optional | This is a container for any-of cases. |
| `CryptoWalletAddress` | [`AccountSafeCryptoWalletAddress`](../../doc/models/containers/account-safe-crypto-wallet-address.md) | Optional | This is a container for any-of cases. |
| `CreatedAt` | `string` | Required | Creation timestamp. |
| `UpdatedAt` | `string` | Required | Last update timestamp. |

## Example (as JSON)

```json
{
  "id": "id2",
  "workspace_id": "b53f6690-3242-4942-9907-885779632832",
  "type": "fiat_bank",
  "name": "name2",
  "created_at": "created_at0",
  "updated_at": "updated_at2",
  "tenant_id": "String3",
  "counterparty_id": "String3",
  "bank_name": "String3",
  "bank_code_type": "String9"
}
```

