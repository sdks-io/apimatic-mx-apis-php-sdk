
# Scheduled Payment Response

*This model accepts additional fields of type array.*

## Structure

`ScheduledPaymentResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `amount` | `?float` | Optional | The monetary amount of the `transaction`. | getAmount(): ?float | setAmount(?float amount): void |
| `createdAt` | `?string` | Optional | The date and time the scheduled payment was created, represented in ISO 8601 format with a timestamp. | getCreatedAt(): ?string | setCreatedAt(?string createdAt): void |
| `description` | `?string` | Optional | A human-readable description of the `scheduled_payment`, for example, Power bill. | getDescription(): ?string | setDescription(?string description): void |
| `guid` | `?string` | Optional | The unique identifier for the scheduled payment. Defined by MX. | getGuid(): ?string | setGuid(?string guid): void |
| `isCompleted` | `?bool` | Optional | Indicates whether the `scheduled_payment` has been paid or not. This field is only applicable to one-time transactions. | getIsCompleted(): ?bool | setIsCompleted(?bool isCompleted): void |
| `isRecurring` | `?bool` | Optional | Deprecated. If required, reach out to MX to discuss an alternative. | getIsRecurring(): ?bool | setIsRecurring(?bool isRecurring): void |
| `merchantGuid` | `?string` | Optional | The unique identifier for the merchant. Defined by MX. | getMerchantGuid(): ?string | setMerchantGuid(?string merchantGuid): void |
| `occursOn` | `?string` | Optional | The date on which the payment is scheduled to occur, given in ISO 8601 format without a timestamp. | getOccursOn(): ?string | setOccursOn(?string occursOn): void |
| `recurrenceDay` | `?int` | Optional | The day of the month where the next payment is expected to occur. | getRecurrenceDay(): ?int | setRecurrenceDay(?int recurrenceDay): void |
| `recurrenceType` | `?string` | Optional | The type of recurrence schedule. | getRecurrenceType(): ?string | setRecurrenceType(?string recurrenceType): void |
| `transactionType` | [`?string(TransactionType)`](../../doc/models/transaction-type.md) | Optional | The type of transaction. Can be either `CREDIT` or `DEBIT`. | getTransactionType(): ?string | setTransactionType(?string transactionType): void |
| `updatedAt` | `?string` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. | getUpdatedAt(): ?string | setUpdatedAt(?string updatedAt): void |
| `userGuid` | `?string` | Optional | The unique identifier for the user. Defined by MX. | getUserGuid(): ?string | setUserGuid(?string userGuid): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "amount": 61.11,
  "created_at": "02/13/2025 18:08:00",
  "description": "Netflix",
  "guid": "SPA-c76e4a85-b2c4-4335-82b7-8f8b8f28c35a",
  "is_completed": false,
  "is_recurring": true,
  "merchant_guid": "MCH-b8a2624c-2176-59ec-c150-37854bc38aa8",
  "occurs_on": "2022-01-15",
  "recurrence_day": 15,
  "recurrence_type": "EVERY_MONTH",
  "transaction_type": "DEBIT",
  "updated_at": "02/13/2025 18:09:00",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

