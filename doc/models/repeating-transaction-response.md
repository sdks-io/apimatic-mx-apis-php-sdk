
# Repeating Transaction Response

*This model accepts additional fields of type array.*

## Structure

`RepeatingTransactionResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountGuid` | `?string` | Optional | The unique identifier for an account. Defined by MX. | getAccountGuid(): ?string | setAccountGuid(?string accountGuid): void |
| `amount` | `?float` | Optional | The monetary amount of the `transaction`. | getAmount(): ?float | setAmount(?float amount): void |
| `description` | `?string` | Optional | Merchant or bill description. | getDescription(): ?string | setDescription(?string description): void |
| `guid` | `?string` | Optional | The unique identifier for the repeating transaction. Defined by MX. | getGuid(): ?string | setGuid(?string guid): void |
| `memberGuid` | `?string` | Optional | The unique identifier for the member. Defined by MX. | getMemberGuid(): ?string | setMemberGuid(?string memberGuid): void |
| `merchantGuid` | `?string` | Optional | The unique identifier for the merchant. Defined by MX. | getMerchantGuid(): ?string | setMerchantGuid(?string merchantGuid): void |
| `lastPostedDate` | `?string` | Optional | Last occurrence date. | getLastPostedDate(): ?string | setLastPostedDate(?string lastPostedDate): void |
| `predictedOccursOn` | `?string` | Optional | Predicted next occurrence. | getPredictedOccursOn(): ?string | setPredictedOccursOn(?string predictedOccursOn): void |
| `recurrenceType` | `?string` | Optional | The frequency at which a transaction is expected to repeat based on historical patterns. See [Supported Recurrence Types](/api-reference/platform-api/reference/transactions-overview#supported-recurrence-types) for full list. This field appears on transaction endpoints where the optional query parameter is defined. | getRecurrenceType(): ?string | setRecurrenceType(?string recurrenceType): void |
| `userGuid` | `?string` | Optional | The unique identifier for the user. Defined by MX. | getUserGuid(): ?string | setUserGuid(?string userGuid): void |
| `repeatingTransactionType` | [`?string(RepeatingTransactionType)`](../../doc/models/repeating-transaction-type.md) | Optional | The type of repeating transaction. | getRepeatingTransactionType(): ?string | setRepeatingTransactionType(?string repeatingTransactionType): void |
| `transactionType` | [`?string(TransactionType)`](../../doc/models/transaction-type.md) | Optional | The type of transaction. Can be either `CREDIT` or `DEBIT`. | getTransactionType(): ?string | setTransactionType(?string transactionType): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "amount": 61.11,
  "description": "Dominion Energy",
  "guid": "RPT-a2264e1a-d2e6-41d9-88d2-2cfdf1143959",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "merchant_guid": "MCH-1b5d7e4d-fa29-95d1-fd0f-540b6f17d986",
  "last_posted_date": "2024-12-09",
  "predicted_occurs_on": "2025-01-09",
  "recurrence_type": "EVERY_MONTH",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

