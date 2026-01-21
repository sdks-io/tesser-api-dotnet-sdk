
# Counterparty

## Structure

`Counterparty`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Unique identifier for the counterparty. |
| `WorkspaceId` | `string` | Required | Workspace this counterparty belongs to. |
| `Classification` | [`ClassificationEnum`](../../doc/models/classification-enum.md) | Required | Classification: 'individual' or 'business'. |
| `TenantId` | [`CounterpartyTenantId`](../../doc/models/containers/counterparty-tenant-id.md) | Optional | This is a container for any-of cases. |
| `IndividualFirstName` | [`CounterpartyIndividualFirstName`](../../doc/models/containers/counterparty-individual-first-name.md) | Optional | This is a container for any-of cases. |
| `IndividualLastName` | [`CounterpartyIndividualLastName`](../../doc/models/containers/counterparty-individual-last-name.md) | Optional | This is a container for any-of cases. |
| `IndividualAddressCountry` | [`CounterpartyIndividualAddressCountry`](../../doc/models/containers/counterparty-individual-address-country.md) | Optional | This is a container for any-of cases. |
| `IndividualDateOfBirth` | [`CounterpartyIndividualDateOfBirth`](../../doc/models/containers/counterparty-individual-date-of-birth.md) | Optional | This is a container for any-of cases. |
| `IndividualNationalIdentificationNumber` | [`CounterpartyIndividualNationalIdentificationNumber`](../../doc/models/containers/counterparty-individual-national-identification-number.md) | Optional | This is a container for any-of cases. |
| `IndividualStreetAddress1` | [`CounterpartyIndividualStreetAddress1`](../../doc/models/containers/counterparty-individual-street-address-1.md) | Optional | This is a container for any-of cases. |
| `IndividualStreetAddress2` | [`CounterpartyIndividualStreetAddress2`](../../doc/models/containers/counterparty-individual-street-address-2.md) | Optional | This is a container for any-of cases. |
| `IndividualCity` | [`CounterpartyIndividualCity`](../../doc/models/containers/counterparty-individual-city.md) | Optional | This is a container for any-of cases. |
| `IndividualState` | [`CounterpartyIndividualState`](../../doc/models/containers/counterparty-individual-state.md) | Optional | This is a container for any-of cases. |
| `IndividualPostalCode` | [`CounterpartyIndividualPostalCode`](../../doc/models/containers/counterparty-individual-postal-code.md) | Optional | This is a container for any-of cases. |
| `BusinessLegalName` | [`CounterpartyBusinessLegalName`](../../doc/models/containers/counterparty-business-legal-name.md) | Optional | This is a container for any-of cases. |
| `BusinessDba` | [`CounterpartyBusinessDba`](../../doc/models/containers/counterparty-business-dba.md) | Optional | This is a container for any-of cases. |
| `BusinessAddressCountry` | [`CounterpartyBusinessAddressCountry`](../../doc/models/containers/counterparty-business-address-country.md) | Optional | This is a container for any-of cases. |
| `BusinessStreetAddress1` | [`CounterpartyBusinessStreetAddress1`](../../doc/models/containers/counterparty-business-street-address-1.md) | Optional | This is a container for any-of cases. |
| `BusinessStreetAddress2` | [`CounterpartyBusinessStreetAddress2`](../../doc/models/containers/counterparty-business-street-address-2.md) | Optional | This is a container for any-of cases. |
| `BusinessCity` | [`CounterpartyBusinessCity`](../../doc/models/containers/counterparty-business-city.md) | Optional | This is a container for any-of cases. |
| `BusinessState` | [`CounterpartyBusinessState`](../../doc/models/containers/counterparty-business-state.md) | Optional | This is a container for any-of cases. |
| `BusinessLegalEntityIdentifier` | [`CounterpartyBusinessLegalEntityIdentifier`](../../doc/models/containers/counterparty-business-legal-entity-identifier.md) | Optional | This is a container for any-of cases. |
| `CreatedAt` | `string` | Required | Creation timestamp in ISO 8601 format. |
| `UpdatedAt` | `string` | Required | Last update timestamp in ISO 8601 format. |

## Example (as JSON)

```json
{
  "id": "id2",
  "workspace_id": "workspace_id4",
  "classification": "individual",
  "tenant_id": "String3",
  "individual_first_name": "String7",
  "individual_last_name": "String3",
  "individual_address_country": "String7",
  "individual_date_of_birth": "String9",
  "created_at": "created_at0",
  "updated_at": "updated_at2"
}
```

