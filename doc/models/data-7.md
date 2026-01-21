
# Data 7

## Structure

`Data7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Unique identifier for the payment |
| `WorkspaceId` | `string` | Required | Workspace ID the payment belongs to |
| `OrganizationReferenceId` | [`Data7OrganizationReferenceId`](../../doc/models/containers/data-7-organization-reference-id.md) | Optional | This is a container for any-of cases. |
| `Direction` | [`Direction1Enum`](../../doc/models/direction-1-enum.md) | Required | Payment direction: 'inbound', 'outbound', 'internal' |
| `PaymentType` | [`PaymentTypeEnum`](../../doc/models/payment-type-enum.md) | Required | Type of payment operation: 'payment' (wallet-to-wallet), 'offramp' (crypto-to-fiat), 'onramp' (fiat-to-crypto), 'withdrawal', 'deposit', or 'transfer'. |
| `SourceAccountId` | [`Data7SourceAccountId`](../../doc/models/containers/data-7-source-account-id.md) | Optional | This is a container for any-of cases. |
| `OriginatorAccountId` | [`Data7OriginatorAccountId`](../../doc/models/containers/data-7-originator-account-id.md) | Optional | This is a container for any-of cases. |
| `BeneficiaryAccountId` | [`Data7BeneficiaryAccountId`](../../doc/models/containers/data-7-beneficiary-account-id.md) | Optional | This is a container for any-of cases. |
| `FromAmount` | `string` | Required | Amount to send. |
| `FromCurrency` | `string` | Required | Source currency code. |
| `FromNetwork` | [`Data7FromNetwork`](../../doc/models/containers/data-7-from-network.md) | Optional | This is a container for any-of cases. |
| `ToAmount` | `string` | Required | Amount to receive. |
| `ToCurrency` | `string` | Required | Destination currency code. |
| `ToNetwork` | [`Data7ToNetwork`](../../doc/models/containers/data-7-to-network.md) | Optional | This is a container for any-of cases. |
| `RiskStatus` | [`RiskStatusEnum`](../../doc/models/risk-status-enum.md) | Required | Current risk status. |
| `RiskStatusReasons` | [`Data7RiskStatusReasons`](../../doc/models/containers/data-7-risk-status-reasons.md) | Optional | This is a container for any-of cases. |
| `RiskReviewedBy` | [`Data7RiskReviewedBy`](../../doc/models/containers/data-7-risk-reviewed-by.md) | Optional | This is a container for any-of cases. |
| `RiskReviewedAt` | [`Data7RiskReviewedAt`](../../doc/models/containers/data-7-risk-reviewed-at.md) | Optional | This is a container for any-of cases. |
| `BalanceStatus` | [`Data7BalanceStatus`](../../doc/models/containers/data-7-balance-status.md) | Optional | This is a container for any-of cases. |
| `BalanceReservedAt` | [`Data7BalanceReservedAt`](../../doc/models/containers/data-7-balance-reserved-at.md) | Optional | This is a container for any-of cases. |
| `Steps` | [`List<Step>`](../../doc/models/step.md) | Optional | Optional list of system-generated steps that make up this payment/transfer route. |
| `CreatedAt` | `DateTime` | Required | ISO 8601 timestamp of creation. |
| `UpdatedAt` | `DateTime` | Required | ISO 8601 timestamp of last update. |
| `ExpiresAt` | `DateTime` | Required | ISO 8601 timestamp when the quote expires. |

## Example (as JSON)

```json
{
  "id": "id4",
  "workspace_id": "workspace_id6",
  "organization_reference_id": "String3",
  "direction": "inbound",
  "payment_type": "onramp",
  "source_account_id": "String3",
  "originator_account_id": "String7",
  "beneficiary_account_id": "String1",
  "from_amount": "from_amount0",
  "from_currency": "from_currency6",
  "from_network": "String3",
  "to_amount": "to_amount6",
  "to_currency": "to_currency8",
  "risk_status": "approved",
  "created_at": "2016-03-13T12:52:32.123Z",
  "updated_at": "2016-03-13T12:52:32.123Z",
  "expires_at": "2016-03-13T12:52:32.123Z"
}
```

