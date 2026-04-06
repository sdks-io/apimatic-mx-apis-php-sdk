
# Processor Owner

*This model accepts additional fields of type array.*

## Structure

`ProcessorOwner`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `guid` | `?string` | Optional | The unique identifier for an account owner. Defined by MX. | getGuid(): ?string | setGuid(?string guid): void |
| `ownerName` | `?string` | Optional | The account owner's name. | getOwnerName(): ?string | setOwnerName(?string ownerName): void |
| `address` | `?string` | Optional | The account owner's street address. | getAddress(): ?string | setAddress(?string address): void |
| `city` | `?string` | Optional | The account owner's city. | getCity(): ?string | setCity(?string city): void |
| `state` | `?string` | Optional | The account owner's state. | getState(): ?string | setState(?string state): void |
| `postalCode` | `?string` | Optional | The account owner's postal code. | getPostalCode(): ?string | setPostalCode(?string postalCode): void |
| `country` | `?string` | Optional | The country name. | getCountry(): ?string | setCountry(?string country): void |
| `email` | `?string` | Optional | The email address associated with the account. | getEmail(): ?string | setEmail(?string email): void |
| `phone` | `?string` | Optional | The phone number associated with the account owner. | getPhone(): ?string | setPhone(?string phone): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "guid": "AOW-e9f9cd45-7d14-4fbf-b23c-7f4a6d7671d6",
  "owner_name": "Janita Pollich",
  "address": "3541 Adrian Street",
  "city": "North Kishaberg",
  "state": "Maine",
  "postal_code": "45054-7764",
  "country": "US",
  "email": "example@example.com",
  "phone": "676-932-5861",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

