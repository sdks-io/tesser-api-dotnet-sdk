
# Create Bank Request

## Structure

`CreateBankRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `WorkspaceId` | `string` | Optional | ID of the workspace. |
| `Name` | `string` | Required | Name of the bank account.<br><br>**Constraints**: *Minimum Length*: `1` |
| `BankName` | `string` | Required | Name of the bank.<br><br>**Constraints**: *Minimum Length*: `1` |
| `BankCodeType` | `string` | Required | Type of bank code (e.g., 'SWIFT').<br><br>**Constraints**: *Minimum Length*: `1` |
| `BankIdentifierCode` | `string` | Required | Bank identifier code value.<br><br>**Constraints**: *Minimum Length*: `1` |
| `BankAccountNumber` | `string` | Required | Bank account number (IBAN, etc).<br><br>**Constraints**: *Minimum Length*: `1` |
| `CounterpartyId` | `string` | Optional | ID of the counterparty owner. |

## Example (as JSON)

```json
{
  "workspace_id": "b53f6690-3242-4942-9907-885779632832",
  "name": "Operating Account - EU",
  "bank_name": "Chase Bank",
  "bank_code_type": "SWIFT",
  "bank_identifier_code": "CHASUS33",
  "bank_account_number": "123456789",
  "counterparty_id": "counterparty_id2"
}
```

