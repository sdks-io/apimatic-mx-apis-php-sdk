
# Split Transaction Request

*This model accepts additional fields of type array.*

## Structure

`SplitTransactionRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `amount` | `float` | Required | The amount of money you want to recategorize. | getAmount(): float | setAmount(float amount): void |
| `description` | `?string` | Optional | Description for the split transaction. | getDescription(): ?string | setDescription(?string description): void |
| `categoryGuid` | `?string` | Optional | The unique identifier for the category. | getCategoryGuid(): ?string | setCategoryGuid(?string categoryGuid): void |
| `memo` | `?string` | Optional | Memo for the split transaction | getMemo(): ?string | setMemo(?string memo): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "amount": 61.11,
  "description": "Chevron Gas",
  "category_guid": "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
  "memo": "Chips and Soda",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

