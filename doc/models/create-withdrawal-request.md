
# Create Withdrawal Request

## Structure

`CreateWithdrawalRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ToAccountId` | `string` | Required | Destination account ID. |
| `FromCurrency` | `string` | Required | Source currency code. |
| `ToCurrency` | `string` | Required | Destination currency code. |
| `FromAmount` | `string` | Optional | Amount to send. Required if to_amount is missing. |
| `ToAmount` | `string` | Optional | Amount to receive. Required if from_amount is missing. |
| `TenantId` | `string` | Optional | Optional tenant ID. |
| `FromAccountId` | `string` | Required | Source account ID. |
| `FromNetwork` | `string` | Required | Network for the withdrawal. |

## Example (as JSON)

```json
{
  "to_account_id": "to_account_id4",
  "from_currency": "from_currency8",
  "to_currency": "to_currency0",
  "from_amount": "from_amount2",
  "to_amount": "to_amount8",
  "tenant_id": "tenant_id6",
  "from_account_id": "from_account_id2",
  "from_network": "from_network4"
}
```

