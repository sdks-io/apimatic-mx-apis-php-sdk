
# Transaction Rule Update Request

*This model accepts additional fields of type array.*

## Structure

`TransactionRuleUpdateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `categoryGuid` | `?string` | Optional | The unique identifier for the category. Defined by MX. | getCategoryGuid(): ?string | setCategoryGuid(?string categoryGuid): void |
| `description` | `?string` | Optional | The matched transaction's `description` will be updated to the string provided here. | getDescription(): ?string | setDescription(?string description): void |
| `matchDescription` | `?string` | Optional | A string used to find a transaction to which the rule will be applied. Transaction matching is based on a comparison of `match_description` to a transaction's cleansed description. | getMatchDescription(): ?string | setMatchDescription(?string matchDescription): void |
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

