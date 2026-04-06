
# Repeating Transaction

*This model accepts additional fields of type array.*

## Structure

`RepeatingTransaction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `repeatingTransactionType` | [`?string(RepeatingTransactionType)`](../../doc/models/repeating-transaction-type.md) | Optional | The type of repeating transaction. | getRepeatingTransactionType(): ?string | setRepeatingTransactionType(?string repeatingTransactionType): void |
| `recurrenceType` | [`?string(RecurrenceType)`](../../doc/models/recurrence-type.md) | Optional | The recurrence type of the repeating transaction. | getRecurrenceType(): ?string | setRecurrenceType(?string recurrenceType): void |
| `guid` | `?string` | Optional | The unique identifier for the repeating transaction. Defined by MX. | getGuid(): ?string | setGuid(?string guid): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "guid": "RPT-065b8b1d-826a-45ce-8487-60ca1510e72a",
  "repeating_transaction_type": "BILL",
  "recurrence_type": "EVERY_OTHER_WEEK",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

