
# Transfer Step

## Structure

`TransferStep`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Unique identifier for the step. |
| `TransferId` | `string` | Required | ID of the parent payment/transfer. |
| `StepSequence` | `int` | Required | Step sequence number (0-based or 1-based).<br><br>**Constraints**: `>= -9007199254740991`, `<= 9007199254740991` |
| `StepType` | [`StepTypeEnum`](../../doc/models/step-type-enum.md) | Required | Step type: 'stablecoin_transfer', 'offramp', 'onramp', 'fiat_transfer'. |
| `FromAccountAssetId` | [`TransferStepFromAccountAssetId`](../../doc/models/containers/transfer-step-from-account-asset-id.md) | Optional | This is a container for any-of cases. |
| `FromAmount` | `string` | Required | Amount sent in this step. |
| `FromCurrency` | `string` | Required | Currency code sent in this step. |
| `ToAccountAssetId` | [`TransferStepToAccountAssetId`](../../doc/models/containers/transfer-step-to-account-asset-id.md) | Optional | This is a container for any-of cases. |
| `ToAmount` | `string` | Required | Amount received in this step. |
| `ToCurrency` | `string` | Required | Currency code received in this step. |
| `TransactionHash` | [`TransferStepTransactionHash`](../../doc/models/containers/transfer-step-transaction-hash.md) | Optional | This is a container for any-of cases. |
| `Fees` | [`List<Fee1>`](../../doc/models/fee-1.md) | Optional | List of fees associated with this step. |
| `ProviderKey` | [`TransferStepProviderKey`](../../doc/models/containers/transfer-step-provider-key.md) | Optional | This is a container for any-of cases. |
| `Status` | [`StatusEnum`](../../doc/models/status-enum.md) | Required | Step status: 'created', 'submitted', 'confirmed', 'finalized', 'failed'. |
| `StatusReasons` | `List<List<string>>` | Optional | Array of reasons explaining the current status (if any). |
| `SubmittedAt` | [`TransferStepSubmittedAt`](../../doc/models/containers/transfer-step-submitted-at.md) | Optional | This is a container for any-of cases. |
| `ConfirmedAt` | [`TransferStepConfirmedAt`](../../doc/models/containers/transfer-step-confirmed-at.md) | Optional | This is a container for any-of cases. |
| `FinalizedAt` | [`TransferStepFinalizedAt`](../../doc/models/containers/transfer-step-finalized-at.md) | Optional | This is a container for any-of cases. |
| `CompletedAt` | [`TransferStepCompletedAt`](../../doc/models/containers/transfer-step-completed-at.md) | Optional | This is a container for any-of cases. |
| `FailedAt` | [`TransferStepFailedAt`](../../doc/models/containers/transfer-step-failed-at.md) | Optional | This is a container for any-of cases. |
| `CreatedAt` | `DateTime` | Required | ISO 8601 timestamp of creation. |
| `UpdatedAt` | `DateTime` | Required | ISO 8601 timestamp of last update. |
| `FromAccountId` | [`TransferStepFromAccountId`](../../doc/models/containers/transfer-step-from-account-id.md) | Optional | This is a container for any-of cases. |
| `ToAccountId` | [`TransferStepToAccountId`](../../doc/models/containers/transfer-step-to-account-id.md) | Optional | This is a container for any-of cases. |

## Example (as JSON)

```json
{
  "id": "id4",
  "transfer_id": "transfer_id0",
  "step_sequence": 244,
  "step_type": "stablecoin_transfer",
  "from_account_asset_id": "String5",
  "from_amount": "from_amount0",
  "from_currency": "from_currency6",
  "to_account_asset_id": "String5",
  "to_amount": "to_amount6",
  "to_currency": "to_currency8",
  "transaction_hash": "String1",
  "fees": [
    {
      "fee_amount": "fee_amount2",
      "fee_currency": "fee_currency8",
      "type": "type0",
      "metadata": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "fee_amount": "fee_amount2",
      "fee_currency": "fee_currency8",
      "type": "type0",
      "metadata": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "provider_key": "alfred",
  "status": "submitted",
  "created_at": "2016-03-13T12:52:32.123Z",
  "updated_at": "2016-03-13T12:52:32.123Z"
}
```

