
# Update Counterparty Request

## Structure

`UpdateCounterpartyRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Classification` | [`ClassificationEnum?`](../../doc/models/classification-enum.md) | Optional | Classification: 'individual' or 'business'. |
| `TenantId` | [`UpdateCounterpartyRequestTenantId`](../../doc/models/containers/update-counterparty-request-tenant-id.md) | Optional | This is a container for any-of cases. |
| `IndividualFirstName` | [`UpdateCounterpartyRequestIndividualFirstName`](../../doc/models/containers/update-counterparty-request-individual-first-name.md) | Optional | This is a container for any-of cases. |
| `IndividualLastName` | [`UpdateCounterpartyRequestIndividualLastName`](../../doc/models/containers/update-counterparty-request-individual-last-name.md) | Optional | This is a container for any-of cases. |
| `IndividualAddressCountry` | [`UpdateCounterpartyRequestIndividualAddressCountry`](../../doc/models/containers/update-counterparty-request-individual-address-country.md) | Optional | This is a container for any-of cases. |
| `BusinessLegalName` | [`UpdateCounterpartyRequestBusinessLegalName`](../../doc/models/containers/update-counterparty-request-business-legal-name.md) | Optional | This is a container for any-of cases. |
| `BusinessDba` | [`UpdateCounterpartyRequestBusinessDba`](../../doc/models/containers/update-counterparty-request-business-dba.md) | Optional | This is a container for any-of cases. |
| `BusinessAddressCountry` | [`UpdateCounterpartyRequestBusinessAddressCountry`](../../doc/models/containers/update-counterparty-request-business-address-country.md) | Optional | This is a container for any-of cases. |

## Example (as JSON)

```json
{
  "classification": "individual",
  "tenant_id": "00001eca-0000-0000-0000-000000000000",
  "individual_first_name": "String1",
  "individual_last_name": "String5",
  "individual_address_country": "String1"
}
```

