
# Account Owner Response

*This model accepts additional fields of type array.*

## Structure

`AccountOwnerResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountGuid` | `?string` | Optional | The unique identifier for an account. Defined by MX. | getAccountGuid(): ?string | setAccountGuid(?string accountGuid): void |
| `address` | `?string` | Optional | The account owner's street address. | getAddress(): ?string | setAddress(?string address): void |
| `city` | `?string` | Optional | The account owner's city. | getCity(): ?string | setCity(?string city): void |
| `country` | `?string` | Optional | The account owner's country. | getCountry(): ?string | setCountry(?string country): void |
| `email` | `?string` | Optional | The email address associated with the account. | getEmail(): ?string | setEmail(?string email): void |
| `firstName` | `?string` | Optional | The account owner's first name. This may also include a middle name. This field will be `null` unless name splitting has been enabled. Contact MX to have this feature enabled. | getFirstName(): ?string | setFirstName(?string firstName): void |
| `guid` | `?string` | Optional | Unique identifier for the account owner. Defined by MX. | getGuid(): ?string | setGuid(?string guid): void |
| `lastName` | `?string` | Optional | The last name of the account holder. | getLastName(): ?string | setLastName(?string lastName): void |
| `memberGuid` | `?string` | Optional | The unique identifier for the member. Defined by MX. | getMemberGuid(): ?string | setMemberGuid(?string memberGuid): void |
| `ownerName` | `?string` | Optional | The account owner's name. | getOwnerName(): ?string | setOwnerName(?string ownerName): void |
| `phone` | `?string` | Optional | The account owner's phone number. | getPhone(): ?string | setPhone(?string phone): void |
| `postalCode` | `?string` | Optional | The account owner's postal code. | getPostalCode(): ?string | setPostalCode(?string postalCode): void |
| `state` | `?string` | Optional | The account owner's state. | getState(): ?string | setState(?string state): void |
| `userGuid` | `?string` | Optional | The unique identifier for the user. Defined by MX. | getUserGuid(): ?string | setUserGuid(?string userGuid): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "address": "3541 Adrian Street",
  "city": "Middlesex",
  "country": "US",
  "email": "example@example.com",
  "first_name": "Josh",
  "guid": "ACO-63dc7714-6fc0-4aa2-a069-c06cdccd1af9",
  "last_name": "Smith",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "owner_name": "Josh Smith",
  "phone": "555-555-5555",
  "postal_code": "00000-0000",
  "state": "VA",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

