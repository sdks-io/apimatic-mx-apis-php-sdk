
# Transaction Rule Create Request

*This model accepts additional fields of type array.*

## Structure

`TransactionRuleCreateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `categoryGuid` | `?string` | Required | The unique identifier for the category. Defined by MX. | getCategoryGuid(): ?string | setCategoryGuid(?string categoryGuid): void |
| `description` | `?string` | Optional | - | getDescription(): ?string | setDescription(?string description): void |
| `matchDescription` | `string` | Required | - | getMatchDescription(): string | setMatchDescription(string matchDescription): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "category_guid": "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
  "description": "Wal-mart food storage",
  "match_description": "Wal-mart",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

