
# Payment Account 1

*This model accepts additional fields of type array.*

## Structure

`PaymentAccount1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountGuid` | `?string` | Optional | The unique identifier for an account. Defined by MX. | getAccountGuid(): ?string | setAccountGuid(?string accountGuid): void |
| `memberGuid` | `?string` | Optional | The unique identifier for the member. Defined by MX. | getMemberGuid(): ?string | setMemberGuid(?string memberGuid): void |
| `userGuid` | `?string` | Optional | The unique identifier for the user. Defined by MX. | getUserGuid(): ?string | setUserGuid(?string userGuid): void |
| `accountName` | `?string` | Optional | The human-readable name for the account. | getAccountName(): ?string | setAccountName(?string accountName): void |
| `accountNumber` | `?array` | Optional | The banking account number associated with a particular account. | getAccountNumber(): ?array | setAccountNumber(?array accountNumber): void |
| `accountType` | [`?string(AccountType)`](../../doc/models/account-type.md) | Optional | The type of account. Some account types may include subtypes. | getAccountType(): ?string | setAccountType(?string accountType): void |
| `availableBalance` | `?float` | Optional | The balance that is available for use in asset accounts like checking and savings.<br><br>`PENDING` transactions are typically (not always) taken into account with the available balance.<br><br>`available_balance` will usually be a positive value for all account types, determined in the same way as the balance field. | getAvailableBalance(): ?float | setAvailableBalance(?float availableBalance): void |
| `balance` | `?float` | Optional | The current balance of the account.<br><br>`PENDING` transactions are typically not taken into account with the current balance, but this may not always be the case.<br><br>The balance will usually be a positive value for all account types. Asset-type accounts (`CHECKING`, `SAVINGS`, `INVESTMENT`) may have a negative balance if they are in overdraft.<br><br>Debt-type accounts (`CREDIT_CARD`, `LOAN`, `LINE_OF_CREDIT`, `MORTGAGE`) may have a negative balance if they are overpaid. | getBalance(): ?float | setBalance(?float balance): void |
| `createdAt` | `?string` | Optional | The date and time the resource was created, represented in ISO 8601 format with a timestamp. | getCreatedAt(): ?string | setCreatedAt(?string createdAt): void |
| `routingNumber` | `?array` | Optional | The routing number for the `account`. | getRoutingNumber(): ?array | setRoutingNumber(?array routingNumber): void |
| `transitNumber` | `?array` | Optional | The five-digit number identifying the branch of a Canadian financial institution. | getTransitNumber(): ?array | setTransitNumber(?array transitNumber): void |
| `updatedAt` | `?string` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. | getUpdatedAt(): ?string | setUpdatedAt(?string updatedAt): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "account_name": "My test account",
  "account_number": 6366816006,
  "account_type": "CHECKING",
  "available_balance": 1000,
  "balance": 1000,
  "created_at": "02/13/2025 18:08:00",
  "routing_number": 242722023,
  "updated_at": "02/13/2025 18:09:00",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

