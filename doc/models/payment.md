
# Payment

## Structure

`Payment`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Unique identifier for the payment. |
| `WorkspaceId` | `string` | Required | Workspace ID the payment belongs to. |
| `OrganizationReferenceId` | [`PaymentOrganizationReferenceId`](../../doc/models/containers/payment-organization-reference-id.md) | Optional | This is a container for any-of cases. |
| `Direction` | [`DirectionEnum`](../../doc/models/direction-enum.md) | Required | Payment direction: 'inbound', 'outbound', 'internal'. |
| `PaymentType` | [`PaymentTypeEnum`](../../doc/models/payment-type-enum.md) | Required | Type of payment operation: 'payment' (wallet-to-wallet), 'offramp' (crypto-to-fiat), 'onramp' (fiat-to-crypto), 'withdrawal', 'deposit', or 'transfer'. |
| `SourceAccountId` | [`PaymentSourceAccountId`](../../doc/models/containers/payment-source-account-id.md) | Optional | This is a container for any-of cases. |
| `OriginatorAccountId` | [`PaymentOriginatorAccountId`](../../doc/models/containers/payment-originator-account-id.md) | Optional | This is a container for any-of cases. |
| `BeneficiaryAccountId` | [`PaymentBeneficiaryAccountId`](../../doc/models/containers/payment-beneficiary-account-id.md) | Optional | This is a container for any-of cases. |
| `FromAmount` | `string` | Required | Amount to send. |
| `FromCurrency` | `string` | Required | Source currency code. |
| `FromNetwork` | [`PaymentFromNetwork`](../../doc/models/containers/payment-from-network.md) | Optional | This is a container for any-of cases. |
| `ToAmount` | `string` | Required | Amount to receive. |
| `ToCurrency` | `string` | Required | Destination currency code. |
| `ToNetwork` | [`PaymentToNetwork`](../../doc/models/containers/payment-to-network.md) | Optional | This is a container for any-of cases. |
| `RiskStatus` | [`RiskStatusEnum`](../../doc/models/risk-status-enum.md) | Required | Current risk status. |
| `RiskStatusReasons` | `List<List<string>>` | Optional | List of reasons for risk status. |
| `RiskReviewedBy` | [`PaymentRiskReviewedBy`](../../doc/models/containers/payment-risk-reviewed-by.md) | Optional | This is a container for any-of cases. |
| `RiskReviewedAt` | [`PaymentRiskReviewedAt`](../../doc/models/containers/payment-risk-reviewed-at.md) | Optional | This is a container for any-of cases. |
| `BalanceStatus` | [`PaymentBalanceStatus`](../../doc/models/containers/payment-balance-status.md) | Optional | This is a container for any-of cases. |
| `BalanceReservedAt` | [`PaymentBalanceReservedAt`](../../doc/models/containers/payment-balance-reserved-at.md) | Optional | This is a container for any-of cases. |
| `Steps` | [`List<Step>`](../../doc/models/step.md) | Optional | Optional list of system-generated steps that make up this payment/transfer route. |
| `CreatedAt` | `DateTime` | Required | ISO 8601 timestamp of creation. |
| `UpdatedAt` | `DateTime` | Required | ISO 8601 timestamp of last update. |
| `ExpiresAt` | `DateTime` | Required | ISO 8601 timestamp when the quote expires. |

## Example (as JSON)

```json
{
  "id": "id8",
  "workspace_id": "workspace_id0",
  "organization_reference_id": "String7",
  "direction": "outbound",
  "payment_type": "payment",
  "source_account_id": "String7",
  "originator_account_id": "String3",
  "beneficiary_account_id": "String7",
  "from_amount": "from_amount4",
  "from_currency": "from_currency0",
  "from_network": "String7",
  "to_amount": "to_amount0",
  "to_currency": "to_currency2",
  "risk_status": "unchecked",
  "created_at": "2016-03-13T12:52:32.123Z",
  "updated_at": "2016-03-13T12:52:32.123Z",
  "expires_at": "2016-03-13T12:52:32.123Z"
}
```

