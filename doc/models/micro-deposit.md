
# Micro Deposit

*This model accepts additional fields of type array.*

## Structure

`MicroDeposit`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountName` | `?string` | Optional | The human-readable name for the account. | getAccountName(): ?string | setAccountName(?string accountName): void |
| `accountNumber` | `string` | Required | The account number associated with the account. This will typically be a masked or partial account number. | getAccountNumber(): string | setAccountNumber(string accountNumber): void |
| `accountType` | [`?string(AccountType)`](../../doc/models/account-type.md) | Required | The type of account. Some account types may include subtypes. | getAccountType(): ?string | setAccountType(?string accountType): void |
| `email` | `?string` | Optional | The email address associated with the account. | getEmail(): ?string | setEmail(?string email): void |
| `firstName` | `?string` | Optional | The account owner's first name. This may also include a middle name. This field will be `null` unless name splitting has been enabled. Contact MX to have this feature enabled. | getFirstName(): ?string | setFirstName(?string firstName): void |
| `lastName` | `?string` | Optional | The last name of the account holder. | getLastName(): ?string | setLastName(?string lastName): void |
| `routingNumber` | `string` | Required | The routing number for the `account`. | getRoutingNumber(): string | setRoutingNumber(string routingNumber): void |
| `errorMessage` | `?string` | Optional | A message describing an error that occurred. | getErrorMessage(): ?string | setErrorMessage(?string errorMessage): void |
| `guid` | `?string` | Optional | The unique identifier for the microdeposit. Defined by MX. | getGuid(): ?string | setGuid(?string guid): void |
| `institutionCode` | `?string` | Optional | The code identifying a financial institution. | getInstitutionCode(): ?string | setInstitutionCode(?string institutionCode): void |
| `institutionName` | `?string` | Optional | An easy-to-read name for an institution. May be `null` for institutions that are not in the MX system. | getInstitutionName(): ?string | setInstitutionName(?string institutionName): void |
| `status` | `?string` | Optional | The name of the current status. See [Microdeposit Statuses](/api-reference/platform-api/reference/microdeposits#microdeposit-statuseses). | getStatus(): ?string | setStatus(?string status): void |
| `updatedAt` | `?string` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. | getUpdatedAt(): ?string | setUpdatedAt(?string updatedAt): void |
| `verifiedAt` | `?string` | Optional | The date and time at which the microdeposit status changed from `DEPOSITED` to `VERIFIED`. | getVerifiedAt(): ?string | setVerifiedAt(?string verifiedAt): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_name": "My test account",
  "account_number": "3331261",
  "account_type": "CHECKING",
  "email": "example@example.com",
  "first_name": "Josh",
  "last_name": "Grobanne",
  "routing_number": "091000019",
  "guid": "MIC-09ba578e-8448-4f7f-89e1-b62ff2517edb",
  "institution_code": "mxbank",
  "institution_name": "MX Bank",
  "status": "INITIATED",
  "updated_at": "02/13/2025 18:09:00",
  "error_message": "error_message6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

