
# Budget Response Body

*This model accepts additional fields of type array.*

## Structure

`BudgetResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `budget` | [`?BudgetResponse`](../../doc/models/budget-response.md) | Optional | - | getBudget(): ?BudgetResponse | setBudget(?BudgetResponse budget): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "budget": {
    "amount": 113.12,
    "category_guid": "category_guid6",
    "created_at": "created_at8",
    "guid": "guid4",
    "is_exceeded": false,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

