
# Ach Return Create Request

*This model accepts additional fields of type array.*

## Structure

`AchReturnCreateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountGuid` | `string` | Required | The unique identifier for the account associated with the transaction. Defined by MX. | getAccountGuid(): string | setAccountGuid(string accountGuid): void |
| `accountNumberLastFour` | `?string` | Optional | The last 4 digits of the account number used for the transaction by the Originating Depository Financial Institution (ODFI). | getAccountNumberLastFour(): ?string | setAccountNumberLastFour(?string accountNumberLastFour): void |
| `achInitiatedAt` | `?string` | Optional | The date and time when the transaction was initiated by the Originating Depository Financial Institution (ODFI) in ISO 8601 format without timestamp. | getAchInitiatedAt(): ?string | setAchInitiatedAt(?string achInitiatedAt): void |
| `correctedAccountNumber` | `?string` | Optional | The account number correction reported by the RDFI. Populate only if the `resolution_code` is `NOTICE_OF_CHANGE`. | getCorrectedAccountNumber(): ?string | setCorrectedAccountNumber(?string correctedAccountNumber): void |
| `correctedRoutingNumber` | `?string` | Optional | The routing number correction reported by the RDFI. Populated only if the `resolution_code` is `NOTICE_OF_CHANGE`. Must be a valid 9-digit routing number format. | getCorrectedRoutingNumber(): ?string | setCorrectedRoutingNumber(?string correctedRoutingNumber): void |
| `id` | `string` | Required | Client-defined identifier for this specific return submission. Allows you to track and reference you requests. | getId(): string | setId(string id): void |
| `memberGuid` | `string` | Required | The unique identifier for the member associated with the transaction. Defined by MX. | getMemberGuid(): string | setMemberGuid(string memberGuid): void |
| `returnAccountNumber` | `?string` | Optional | Incorrect account number used in the ACH transaction. | getReturnAccountNumber(): ?string | setReturnAccountNumber(?string returnAccountNumber): void |
| `returnCode` | `string` | Required | A short, machine-readable code that categorizes the type of resolution or reason for the status. See [Resolution Codes](/api-reference/platform-api/reference/ach-return-fields/#resolution-codes) for a complete list. | getReturnCode(): string | setReturnCode(string returnCode): void |
| `returnNotes` | `?string` | Optional | Notes that you set to inform MX on internal ACH processing. | getReturnNotes(): ?string | setReturnNotes(?string returnNotes): void |
| `returnRoutingNumber` | `?string` | Optional | Incorrect routing number used in the ACH transaction. | getReturnRoutingNumber(): ?string | setReturnRoutingNumber(?string returnRoutingNumber): void |
| `returnedAt` | `?string` | Optional | The date and time when the return was reported by the Receiving Financial Depository Institution (RDFI) in ISO 8601 format without timestamp. | getReturnedAt(): ?string | setReturnedAt(?string returnedAt): void |
| `secCode` | `?string` | Optional | The SEC code (Standard Entry Class Code)–a three-letter code describing how a payment was authorized (for example, `WEB`). See [SEC Codes](#sec-codes) for a complete list. | getSecCode(): ?string | setSecCode(?string secCode): void |
| `transactionAmount` | `?float` | Optional | The amount of the transaction. | getTransactionAmount(): ?float | setTransactionAmount(?float transactionAmount): void |
| `transactionAmountRange` | `?float` | Optional | The transaction amount range, used for impact assessment. | getTransactionAmountRange(): ?float | setTransactionAmountRange(?float transactionAmountRange): void |
| `userGuid` | `string` | Required | MX-defined identifier for the user associated with the ACH return. | getUserGuid(): string | setUserGuid(string userGuid): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "account_number_last_four": "1234",
  "ach_initiated_at": "02/13/2025 18:08:00",
  "id": "client_ach_id_1234",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "return_account_number": "null",
  "return_code": "R01",
  "return_notes": "null",
  "return_routing_number": "null",
  "returned_at": "02/13/2025 18:09:00",
  "sec_code": "PPD",
  "transaction_amount": 225.84,
  "transaction_amount_range": 0,
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "corrected_account_number": "corrected_account_number8",
  "corrected_routing_number": "corrected_routing_number4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

