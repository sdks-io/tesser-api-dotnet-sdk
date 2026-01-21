
# Currency

## Structure

`Currency`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | Display name for the currency (e.g., 'Circle USD') |
| `Key` | `string` | Required | Currency code/key (e.g., 'USDC', 'USD') |
| `Decimals` | `double` | Required | Number of decimal places for the currency |
| `Network` | [`CurrencyNetwork`](../../doc/models/containers/currency-network.md) | Required | This is a container for any-of cases. |

## Example (as JSON)

```json
{
  "name": "name8",
  "key": "key8",
  "decimals": 116.22,
  "network": "String5"
}
```

