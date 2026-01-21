
# Fee

## Structure

`Fee`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FeeAmount` | `string` | Required | Fee amount. |
| `FeeCurrency` | `string` | Required | Fee currency code. |
| `Type` | `string` | Required | Fee type (e.g., 'gas', 'provider'). |
| `Metadata` | [`FeeMetadata`](../../doc/models/containers/fee-metadata.md) | Optional | This is a container for any-of cases. |

## Example (as JSON)

```json
{
  "fee_amount": "fee_amount6",
  "fee_currency": "fee_currency6",
  "type": "type8",
  "metadata": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

