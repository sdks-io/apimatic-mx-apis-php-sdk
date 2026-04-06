
# Account Owner

*This model accepts additional fields of type array.*

## Structure

`AccountOwner`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountGuid` | `?string` | Optional | The unique identifier for an account. Defined by MX. | getAccountGuid(): ?string | setAccountGuid(?string accountGuid): void |
| `memberGuid` | `?string` | Optional | The unique identifier for the member. Defined by MX. | getMemberGuid(): ?string | setMemberGuid(?string memberGuid): void |
| `userGuid` | `?string` | Optional | The unique identifier for the user. Defined by MX. | getUserGuid(): ?string | setUserGuid(?string userGuid): void |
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
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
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

