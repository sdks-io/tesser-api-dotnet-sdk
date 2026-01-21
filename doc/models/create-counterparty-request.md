
# Create Counterparty Request

## Structure

`CreateCounterpartyRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Classification` | [`ClassificationEnum`](../../doc/models/classification-enum.md) | Required | Classification: 'individual' or 'business'. |
| `TenantId` | [`CreateCounterpartyRequestTenantId`](../../doc/models/containers/create-counterparty-request-tenant-id.md) | Optional | This is a container for any-of cases. |
| `IndividualFirstName` | [`CreateCounterpartyRequestIndividualFirstName`](../../doc/models/containers/create-counterparty-request-individual-first-name.md) | Optional | This is a container for any-of cases. |
| `IndividualLastName` | [`CreateCounterpartyRequestIndividualLastName`](../../doc/models/containers/create-counterparty-request-individual-last-name.md) | Optional | This is a container for any-of cases. |
| `IndividualAddressCountry` | [`CreateCounterpartyRequestIndividualAddressCountry`](../../doc/models/containers/create-counterparty-request-individual-address-country.md) | Optional | This is a container for any-of cases. |
| `IndividualDateOfBirth` | [`CreateCounterpartyRequestIndividualDateOfBirth`](../../doc/models/containers/create-counterparty-request-individual-date-of-birth.md) | Optional | This is a container for any-of cases. |
| `IndividualNationalIdentificationNumber` | [`CreateCounterpartyRequestIndividualNationalIdentificationNumber`](../../doc/models/containers/create-counterparty-request-individual-national-identification-number.md) | Optional | This is a container for any-of cases. |
| `IndividualStreetAddress1` | [`CreateCounterpartyRequestIndividualStreetAddress1`](../../doc/models/containers/create-counterparty-request-individual-street-address-1.md) | Optional | This is a container for any-of cases. |
| `IndividualStreetAddress2` | [`CreateCounterpartyRequestIndividualStreetAddress2`](../../doc/models/containers/create-counterparty-request-individual-street-address-2.md) | Optional | This is a container for any-of cases. |
| `IndividualCity` | [`CreateCounterpartyRequestIndividualCity`](../../doc/models/containers/create-counterparty-request-individual-city.md) | Optional | This is a container for any-of cases. |
| `IndividualState` | [`CreateCounterpartyRequestIndividualState`](../../doc/models/containers/create-counterparty-request-individual-state.md) | Optional | This is a container for any-of cases. |
| `IndividualPostalCode` | [`CreateCounterpartyRequestIndividualPostalCode`](../../doc/models/containers/create-counterparty-request-individual-postal-code.md) | Optional | This is a container for any-of cases. |
| `BusinessLegalName` | [`CreateCounterpartyRequestBusinessLegalName`](../../doc/models/containers/create-counterparty-request-business-legal-name.md) | Optional | This is a container for any-of cases. |
| `BusinessDba` | [`CreateCounterpartyRequestBusinessDba`](../../doc/models/containers/create-counterparty-request-business-dba.md) | Optional | This is a container for any-of cases. |
| `BusinessAddressCountry` | [`CreateCounterpartyRequestBusinessAddressCountry`](../../doc/models/containers/create-counterparty-request-business-address-country.md) | Optional | This is a container for any-of cases. |
| `BusinessStreetAddress1` | [`CreateCounterpartyRequestBusinessStreetAddress1`](../../doc/models/containers/create-counterparty-request-business-street-address-1.md) | Optional | This is a container for any-of cases. |
| `BusinessStreetAddress2` | [`CreateCounterpartyRequestBusinessStreetAddress2`](../../doc/models/containers/create-counterparty-request-business-street-address-2.md) | Optional | This is a container for any-of cases. |
| `BusinessCity` | [`CreateCounterpartyRequestBusinessCity`](../../doc/models/containers/create-counterparty-request-business-city.md) | Optional | This is a container for any-of cases. |
| `BusinessState` | [`CreateCounterpartyRequestBusinessState`](../../doc/models/containers/create-counterparty-request-business-state.md) | Optional | This is a container for any-of cases. |
| `BusinessLegalEntityIdentifier` | [`CreateCounterpartyRequestBusinessLegalEntityIdentifier`](../../doc/models/containers/create-counterparty-request-business-legal-entity-identifier.md) | Optional | This is a container for any-of cases. |

## Example (as JSON)

```json
{
  "classification": "individual",
  "tenant_id": "0000073e-0000-0000-0000-000000000000",
  "individual_first_name": "String3",
  "individual_last_name": "String7",
  "individual_address_country": "String3",
  "individual_date_of_birth": "String7"
}
```

